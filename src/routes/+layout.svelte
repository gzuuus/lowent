<script lang="ts">
	import { ModeWatcher } from 'mode-watcher';
	import '../app.css';
	import { Toaster } from '$lib/components/ui/sonner/index.js';
	import Header from '$lib/components/Header.svelte';

	let { children } = $props();
</script>

<ModeWatcher />
<Header />
<Toaster richColors />

<div class="relative z-10 container mx-auto px-4 pt-20 pb-8">
	{@render children()}
</div>
