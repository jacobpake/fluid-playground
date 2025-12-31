<script lang="ts">
	import { loadFigureSrc } from '$lib/fluid/App.LoadFigure';
	import { onMount } from 'svelte';

	let { spec, src } = $props();

	onMount(() => {
		loadFigureSrc(spec)('fig')(src)();
	});
</script>

<div>
	<div id="fig">
		<div>Loading Figure</div>
	</div>

	<div class="hidden" id="fig-input"></div>
</div>
