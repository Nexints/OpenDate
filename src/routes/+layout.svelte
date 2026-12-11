<script>
	import './layout.css';
	import favicon from '#lib/assets/favicon.svg';
	import { setContext } from 'svelte';
	import { onMount } from 'svelte';

	/** @type {{children: import('svelte').Snippet}} */
	let { children } = $props();
	let darkMode = $state(false);

	// Set the theme
	setContext('theme', {
		get isDarkMode() {
			return darkMode;
		},
		get darkMode() {
			return darkMode;
		},
		set darkMode(value) {
			darkMode = value;
		}
	});
	onMount(() => {
		const savedTheme = localStorage.getItem('theme') ?? localStorage.getItem('todo-theme');

		if (savedTheme) {
			darkMode = savedTheme === 'dark';
		} else {
			darkMode = window.matchMedia('(prefers-color-scheme: dark)').matches;
		}

		document.documentElement.classList.toggle('dark', darkMode);
	});

	const currentYear = new Date().getFullYear();

	function toggleDarkMode() {
		darkMode = !darkMode;

		document.documentElement.classList.toggle('dark', darkMode);
		localStorage.setItem('theme', darkMode ? 'dark' : 'light');
	}
	const CONFIG = {
		personal: {
			name: 'Nexint',
			blurb: "Hi, I'm Nexint!",
			initials: 'Nex.',
			title: 'Composer / Content Creator',
			profileImage: '/pfp.png',
			paragraph: [
				'Working to make the best videos, code and projects for you!',
				'Check out the rest of this website!'
			],
			bioParagraph: 'Working to make the best videos and projects for you!',
			bioParagraph2: 'I suck at a lot of things :P'
		},
		backgrounds: {
			light:
				'https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?q=80&w=2564&auto=format&fit=crop',
			dark: '/background.png'
		}
	};
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<title>OpenDate - Nexint</title>
</svelte:head>

<div class={`relative min-h-screen overflow-hidden transition-ally duration-700 ${darkMode ? "bg-black" : "bg-white"}`}>
	<!-- Light background -->
	<div
		class="pointer-events-none fixed inset-0 z-0
           bg-cover bg-center bg-no-repeat
           transition-opacity duration-700"
		class:opacity-0={darkMode}
		class:opacity-50={!darkMode}
		style:background-image={`url('${CONFIG.backgrounds.light}')`}
	></div>

	<!-- Dark background -->
	<div
		class="pointer-events-none fixed inset-0 z-0
           bg-cover bg-center bg-no-repeat
           transition-opacity duration-700"
		class:opacity-50={darkMode}
		class:opacity-0={!darkMode}
		style:background-image={`url('${CONFIG.backgrounds.dark}')`}
	></div>

	<!-- Actual site -->
	<div class="relative z-10 flex min-h-screen flex-col">
	
        <div
            class="border-b border-amber-300 bg-amber-100
             px-4 py-2 text-center text-sm font-semibold text-amber-950"
        >
            This website is a WIP! Expect bugs :P
        </div>
		<!-- Navbar lol -->
		<nav>
			<div class="flex flex-row items-center justify-center py-2">
				<!-- Home -->
				<div class="rounded-4xl bg-white/25 px-2 py-1 flex flex-row min-w-5xl items-center">
					<!-- Individual button-->
					<div class="scale-100 hover:scale-105 transition-all duration-500">
						<a
							class="rounded-4xl bg-white/75 px-2 text-xl font-bold text-gray-800 opacity-100 transition-all duration-500 hover:text-green-600"
							href="/"
						>
							Home
						</a>
					</div>
					<div class="scale-100 hover:scale-105 transition-all duration-500">
						<a
							class="rounded-4xl bg-white/75 px-2 text-xl font-bold text-gray-800 opacity-100 transition-all duration-500 hover:text-green-600"
							href="/"
						>
							Home
						</a>
					</div>
					<button
						class="scale-100 rounded-4xl bg-white/75 px-2 text-xl font-bold text-gray-800 opacity-100 transition-all duration-500 hover:scale-105 hover:text-green-600"
						onclick={() => toggleDarkMode()}
					>
						Toggle Dark Mode
					</button>
				</div>
			</div>
			<a class="text-xl font-bold text-gray-800 hover:text-blue-400 md:text-2xl" href="/">
				OpenDate // Nexint
			</a>
		</nav>

		{@render children()}
	</div>
</div>
