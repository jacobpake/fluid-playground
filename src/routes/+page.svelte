<script lang="ts">
	import CodeMirror from '$lib/CodeMirror.svelte';
	import Figure from '$lib/Figure.svelte';
	import movingAverage from '$lib/assets/moving-average.fld?raw';

	const spec = {
		fluidSrcPath: ['../fluid'],
		inputs: ['methane'],
		query: false,
		linking: false
	};

	let editorSrc = $state(movingAverage);
	let figureSrc = $state(movingAverage);

	let changed = $derived(editorSrc !== figureSrc);

	const updateFigure = () => {
		figureSrc = editorSrc;
	};

	const onkeydown = (event: KeyboardEvent) => {
		if ((event.ctrlKey || event.metaKey) && event.key === 's') {
			event.preventDefault();
			updateFigure();
		}
	};

	const onupdate = (updatedSrc: string) => {
		editorSrc = updatedSrc;
	};
</script>

<svelte:window {onkeydown} />

<div class="flex h-screen w-screen flex-col">
	<div class="flex h-10 items-center justify-end bg-blue-900 align-baseline">
		<div class="mr-4">
			{#if changed}
				<button class="cursor-pointer text-sm text-blue-50">Click to reload</button>
			{:else}
				<p class="text-sm text-blue-300">No changes</p>
			{/if}
		</div>
	</div>
	<div class="flex h-full w-full flex-col lg:flex-row">
		<div class="h-1/2 shrink-0 lg:h-full lg:w-xl">
			<CodeMirror value={movingAverage} {onupdate} />
		</div>

		<div class="flex h-full w-full items-center justify-center bg-gray-100">
			{#key figureSrc}
				<Figure {spec} src={figureSrc}></Figure>
			{/key}
		</div>
	</div>
</div>
