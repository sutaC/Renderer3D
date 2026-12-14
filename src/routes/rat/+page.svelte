<script lang="ts">
	import Canvas from '#lib/comonents/Canvas.svelte';
	import { EngineState } from '#lib/EngineUtils/Engine.ts';
	import { ObjectsShowcase } from '#lib/Showcases/ObjectsShowcase.ts';
	import { onMount, onDestroy } from 'svelte';

	let engine: ObjectsShowcase | undefined = undefined;
	let loading: boolean = true;
	let rpsVisible: boolean = false;
	let accOn: boolean = false;
	let rainbowOn: boolean = false;
	let bouncingOn: boolean = false;
	let dancingOn: boolean = false;
	let invertedOn: boolean = false;
	let headerText: string = 'Horizontally spinning';
	let rps: string = (240 / 360).toFixed(2);

	const hexColorRegex = /#[0-9a-fA-F]{6}/;

	const hexToHSV = (hex: string) => {
		const r = parseInt(hex.substring(1, 3), 16) / 255,
			g = parseInt(hex.substring(3, 5), 16) / 255,
			b = parseInt(hex.substring(5, 7), 16) / 255;
		const v = Math.max(r, g, b),
			c = v - Math.min(r, g, b);
		const h = c && (v == r ? (g - b) / c : v == g ? 2 + (b - r) / c : 4 + (r - g) / c);
		return [60 * (h < 0 ? h + 6 : h), v && c / v, v];
	};

	const hsvToRGB = (h: number, s: number, v: number) => {
		const f = (n: number, k = (n + h / 60) % 6) =>
			Math.round((v - v * s * Math.max(Math.min(k, 4 - k, 1), 0)) * 255);
		return (
			'#' +
			f(5).toString(16).padStart(2, '0') +
			f(3).toString(16).padStart(2, '0') +
			f(1).toString(16).padStart(2, '0')
		);
	};

	onMount(() => {
		// --- canvas ---
		const canvas = document.getElementById('cvs') as HTMLCanvasElement;
		const resolution: { width: number; height: number } = JSON.parse(
			localStorage.getItem('resolution') || '{"width":1280,"height":720}'
		);
		canvas.width = resolution.width;
		canvas.height = resolution.height;

		// --- params ---
		const init = {
			speed: 240,
			color: '#664445',
			axis: { x: false, y: true, z: false },
			xmas: false
		};

		const params = new URLSearchParams(location.search);
		/**
		 *
		 *                       		 @  %#=*      %#**#%
		 *                              ++#%+#%%%% *+++++****##
		 *                             %==+%#*%*##*+#=========+*#
		 *                             %*==%**++*+============+***#
		 *                             @##++*+=+*+*===+====*===%**#%
		 *                           %#*====+=+*+==--------=====+*#%
		 *                          **+=+=-------==--------=====+**#%@
		 *                         #*+------------=*---==---=====**#%%
		 *                        ++----------=*===----=====+====**#%%%
		 *                       ##=----==+#***+===---===========+**%%%
		 *                      ++----=*###****++=--============++*#@@*++
		 *                     %+---######*****+++=====*#*+====*++##@%*+++#*
		 *                    *+=#*####%%@@@@@@@%*+==+######+++=++#%@@%#**%++++
		 *                    @%#%@@          %#@@%=+@@@@@%%%#++%%%@    @@@%*+++*++***
		 *                                    %*% #=#   @%%#%@@#%%@          @@@%*+++++#++++++++%*****
		 *                                @%#%%%%%%*+#+*##%***%**                    @@@@@@@%%##%%*******#%@
		 *                                %*%#%=*#%%%*%#-***+*%%@
		 *
		 * To enable param options:
		 * - Color: `color=%23ffffff` ('#' must be uri encoded)
		 * - Speed: `speed=-240`
		 * - Axis rotation: `axis=xyz` (when parameter present only selected axes x|y|z will rotate)
		 * - Acceleration: `acc` (enabled when present)
		 * - Rps visibility: `rps` (visible when present)
		 * - Header text: `text`
		 * - Rainbow: `rainbow` (enabled when present)
		 * - Bouncing: 'bouncing' (enabled when present)
		 * - Dancing: 'dancing' (enabled when present)
		 * - Inverted: 'inverted' (enabled when present)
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
			else if (params.has('rainbow')) init.color = '#44ccff';
			const newAxis = params.get('axis');
			if (newAxis) {
				init.axis.x = newAxis.includes('x');
				init.axis.y = newAxis.includes('y');
				init.axis.z = newAxis.includes('z');
			}
			headerText = params.get('text') ?? headerText;
			if (params.has('acc')) accOn = true;
			if (params.has('rps')) rpsVisible = true;
			if (params.has('rainbow')) rainbowOn = true;
			if (params.has('bouncing')) bouncingOn = true;
			if (params.has('dancing')) dancingOn = true;
			if (params.has('inverted')) invertedOn = true;
			if (params.has('xmas')) init.xmas = true;
		}

		// --- engine ---
		engine = new ObjectsShowcase(canvas);
		engine.rotate = { ...init.axis };
		engine.speed = init.speed;

		engine.onready = async (eng) => {
			await eng.shapeController.loadType(init.xmas ? 'rat-xmas' : 'rat');
			eng.shapeController.setSize(resolution.width / 4);
			eng.shapeController.setColor(init.color);
			eng.shapeController.setOrigin({ x: 0, y: -0.5, z: 10 });
			if (invertedOn) eng.shapeController.setScale({ x: -1, y: 1, z: 1 });
			eng.run();
			loading = false;
		};
		engine.onfail = (error) => {
			console.error('Error ocurred in engine workflow: ', error);
		};

		// Rainbow
		const rainbowRate = 30;
		engine.addUpdateListener((obj, dt) => {
			if (!rainbowOn) return;
			let [h, s, v] = hexToHSV(obj.shapeController.getColor());
			h += rainbowRate * dt;
			obj.shapeController.setColor(hsvToRGB(h, s, v));
		});

		// Bouncing
		let timerBounceAndDance = 0;
		const bounceAndDanceRate = 12;
		engine.addUpdateListener((obj, dt) => {
			if (!bouncingOn) return;
			timerBounceAndDance += dt * bounceAndDanceRate;
			let x = 1.0 - Math.sin(timerBounceAndDance) / 4.0;
			let y = Math.sin(timerBounceAndDance) / 2.0 + 1.0;
			let z = x;
			if (invertedOn) x *= -1;
			obj.shapeController.setScale({ x, y, z });
		});

		// Dancing
		engine.addUpdateListener((obj, dt) => {
			if (!dancingOn) return;
			if (!bouncingOn) timerBounceAndDance += dt * bounceAndDanceRate;
			let yx = Math.sin((timerBounceAndDance + 0.5) / 2.0) / 1.5;
			obj.shapeController.setShear({ xy: 0, xz: 0, yz: 0, yx, zx: 0, zy: 0 });
		});

		// Acceleration
		const accRate = 1;
		engine.addUpdateListener((obj, dt) => {
			if (!accOn) return;
			if (obj.speed < 0) {
				obj.speed -= accRate * dt;
			} else {
				obj.speed += accRate * dt;
			}
			rps = (obj.speed / 360).toFixed(2);
		});

		// --- window ---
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
		if (engine?.getState() === EngineState.running) engine.stop();
	});
</script>

<svelte:window
	onkeydown={(e) => {
		if (e.key === 's') rpsVisible = !rpsVisible;
		else if (e.key === 'a') accOn = !accOn;
		else if (e.key === 'r') {
			rainbowOn = !rainbowOn;
			if (rainbowOn) engine?.shapeController.setColor('#44ccff');
			else engine?.shapeController.setColor('#664445');
		} else if (e.key === 'b') bouncingOn = !bouncingOn;
		else if (e.key === 'd') dancingOn = !dancingOn;
		else if (e.key === 'i') {
			invertedOn = !invertedOn;
			if (!engine) return;
			const s = engine.shapeController.getScale();
			s.x = Math.abs(s.x) * (invertedOn ? -1 : 1);
			engine.shapeController.setScale(s);
		}
	}}
/>

<svelte:head>
	<title>Renderer3D | Rat</title>
</svelte:head>

<h1 id="rath">{headerText} rat</h1>

<span class={`rps ${rpsVisible ? '' : 'hidden'} ${accOn ? 'acc' : ''}`}>{rps} rps</span>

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
