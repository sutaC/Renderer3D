<script lang="ts">
	import Canvas from '#lib/comonents/Canvas.svelte';
	import { EngineState } from '#lib/EngineUtils/Engine.ts';
	import { ObjectsShowcase } from '#lib/Showcases/ObjectsShowcase.ts';
	import { onMount, onDestroy } from 'svelte';

	let engine: ObjectsShowcase | undefined = undefined;
	let loading: boolean = true;
	let accIntervalId: NodeJS.Timeout | undefined;
	let rainbowIntervalId: NodeJS.Timeout | undefined;
	let rpfVisible: boolean = false;
	let accOn: boolean = false;
	let rainbowOn: boolean = false;
	let headerText: string = 'Horizontally spinning';

	const hexColorRegex = /#[0-9a-fA-F]{6}/;

	const toggleAcc = () => {
		accOn = !accOn;
		if (accOn)
			accIntervalId = setInterval(() => {
				if (engine) {
					if (engine.speed < 0) {
						engine.speed--;
					} else {
						engine.speed++;
					}
				}
			}, 1000);
		else {
			clearInterval(accIntervalId);
			accIntervalId = undefined;
		}
        };

        const toggleRainbow = () => {
		rainbowOn = !rainbowOn;
		if (rainbowOn)
		        rainbowIntervalId = setInterval(() => {
                        if(engine){
		                let [r,g,b] = hexToRGB(engine?.shapeController.getColor())
		                let [h,s,v] = rgbToHSV(r,g,b);
		                h+=3;
		                [r,g,b] = hsvToRGB(h,s,v);
		                engine.shapeController.setColor(rgbToHex(r,g,b));
                      }
			}, 100);
		else {
			clearInterval(rainbowIntervalId);
			rainbowIntervalId = undefined;
		}
        };

	const hexToRGB = (hex:string) => {
	        let result = /^#?([a-f\d]{2})([a-f\d]{2})([a-f\d]{2})$/i.exec(hex);
                return result ? [
		        parseInt(result[1], 16),
		        parseInt(result[2], 16),
		        parseInt(result[3], 16)
                ] : null;
        };

        const componentToHex = (c:number) => {
	        let hex = c.toString(16);
                return hex.length == 1 ? "0" + hex : hex;
        };

	const rgbToHex = (r:number ,g:number ,b:number) => {
	        return "#" + componentToHex(r) + componentToHex(g) + componentToHex(b);
        };

        const rgbToHSV = (r:number, g:number, b:number) => {
	          r /= 255;
	          g /= 255;
	          b /= 255;
	          let v=Math.max(r,g,b), c=v-Math.min(r,g,b);
                  let h= c && ((v==r) ? (g-b)/c : ((v==g) ? 2+(b-r)/c : 4+(r-g)/c)); 
                  return [60*(h<0?h+6:h), v&&c/v, v];
        };

        const hsvToRGB = (h:number, s:number, v:number) => {
	          let f= (n,k=(n+h/60)%6) => Math.round((v - v*s*Math.max( Math.min(k,4-k,1), 0))*255);
                  return [f(5),f(3),f(1)];
        };

	onMount(() => {
		const canvas = document.getElementById('cvs') as HTMLCanvasElement;
		// Canvas size
		const resolution: { width: number; height: number } = JSON.parse(
			localStorage.getItem('resolution') || '{"width":1280,"height":720}'
		);
		canvas.width = resolution.width;
		canvas.height = resolution.height;

		const init = {
			speed: 240,
			color: '#664445',
			axis: { x: false, y: true, z: false }
		};

		const params = new URLSearchParams(location.search);
		/**
		 * To enable param options:
		 * - Color: `color=%23ffffff` ('#' must be uri encoded)
		 * - Speed: `speed=-240`
		 * - Axis rotation: `axis=xyz` (when parameter present only selected axes x|y|z will rotate)
		 * - Acceleration: `acc` (enabled when present)
		 * - Rpf visibility: `rpf` (visible when present)
		 * - Header text: `text`
		 * - Rainbow: `rainbow` (enabled when present)
		 */
		try {
			const newSpeed = Number.parseInt(params.get('speed') ?? init.speed.toString());
			if (!Number.isSafeInteger(newSpeed)) throw TypeError();
			init.speed = newSpeed;
		} catch {
			console.error('Invalid speed parameter');
		}
		{
			const newColor = params.get('color');
			if (newColor)
				if (hexColorRegex.test(newColor)) init.color = newColor;
				else console.error('Invalid color parameter');
			else if (params.has('rainbow'))
			        init.color = '#44ccff';
			const newAxis = params.get('axis');
			if (newAxis) {
				init.axis.x = newAxis.includes('x');
				init.axis.y = newAxis.includes('y');
				init.axis.z = newAxis.includes('z');
			}
			headerText = params.get('text') ?? headerText;
			if (params.has('acc')) toggleAcc();
			if (params.has('rpf')) rpfVisible = true;
			if (params.has('rainbow')) toggleRainbow();
		}

		engine = new ObjectsShowcase(canvas);
		engine.rotate = { ...init.axis };
		engine.speed = init.speed;

		engine.onready = async (eng) => {
			await eng.shapeController.loadType('rat');
			eng.shapeController.setSize(resolution.width / 4);
			eng.shapeController.setColor(init.color);
			eng.shapeController.setOrigin({ x: 0, y: -0.5, z: 10 });
			eng.run();
			loading = false;
		};
		engine.onfail = (error) => {
			console.error('Error ocurred in engine workflow: ', error);
		};

		window.setSpeed = (s: number) => {
			if (!engine) return;
			if (typeof s !== 'number' || !Number.isSafeInteger(s)) {
				console.error('Invalid integer provided.');
				return;
			}
			engine.speed = s;
		};
		window.getSpeed = () => engine?.speed;

		window.setAxis = (s: string) => {
			if (!engine) return;
			if (typeof s !== 'string' || s.length !== 2) {
				console.error('Wrong format. Please use argument of format (+|-)(x|y|z)');
				return;
			}

			let direction;
			if (s[0] === '+') direction = true;
			else if (s[0] === '-') direction = false;
			else {
				console.error('Wrong format. Please use argument of format (+|-)(x|y|z)');
				return;
			}

			if (s[1] === 'x') engine.rotate.x = direction;
			else if (s[1] === 'y') engine.rotate.y = direction;
			else if (s[1] === 'z') engine.rotate.z = direction;
			else console.error('Wrong format. Please use argument of format (+|-)(x|y|z)');
		};

		window.getAxis = () => {
			if (!engine) return undefined;
			let ret = '';

			if (engine.rotate.x) ret += 'x';
			else ret += '-';

			if (engine.rotate.y) ret += 'y';
			else ret += '-';

			if (engine.rotate.z) ret += 'z';
			else ret += '-';

			return ret;
		};

		window.setColor = (s: string) => {
			if (!engine) return;
			if (typeof s !== 'string' || !hexColorRegex.test(s)) {
				console.error('Please input a valid hex color with # at the begining');
				return;
			}
			engine.shapeController.setColor(s);
		};

		window.getColor = () => engine?.shapeController.getColor();
	});

	onDestroy(() => {
		if (engine) {
			// Engine running
			if (engine.getState() === EngineState.running) {
				engine.stop();
			}
		}
		clearInterval(accIntervalId);
		accIntervalId = undefined;
	});
</script>

<svelte:window
	onkeydown={(e) => {
		if (e.key === 's') rpfVisible = !rpfVisible;
		else if (e.key === 'a') toggleAcc();
	        else if (e.key === 'r') toggleRainbow();
	}}
/>

<svelte:head>
	<title>Renderer3D | Rat</title>
</svelte:head>

<h1 id="rath">{headerText} rat</h1>

<span class={`rps ${rpfVisible ? '' : 'hidden'} ${accOn ? 'acc' : ''}`}
	>{((engine?.speed ?? 240) / 360).toFixed(2)} rps</span
>

<Canvas id="cvs" {loading} />

<style>
	:global(body) {
		background-color: #191519;
		min-height: 100vh;
		display: flex;
		justify-content: center;
		align-items: center;
	}
	:global(#cvs) {
		background-color: #191519;
		border: none;
		box-shadow: none;
	}
	#rath {
		position: absolute;
		color: black;
		background-color: white;
		width: 100%;
		padding: 1rem;
		height: fit-content;
		inset: 0;
		text-align: center;
		font-family: sans-serif;
		font-weight: normal;
		margin: 0;
		text-overflow: ellipsis;
		word-wrap: break-word;
		overflow: hidden;
		@supports (line-clamp: 2) {
			line-clamp: 2;
		}
		@supports not (line-clamp: 2) {
			max-height: 17vh;
		}
	}
	.hidden {
		display: none;
	}
	.rps {
		position: absolute;
		left: 0;
		bottom: 0;
		width: 100%;
		height: fit-content;
		text-align: center;
		padding: 0.5rem;
		color: white;
	}
	.acc {
		color: red;
	}
</style>
