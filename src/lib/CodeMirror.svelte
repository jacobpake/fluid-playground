<script lang="ts">
	import { python } from '@codemirror/lang-python';
	import { EditorView } from '@codemirror/view';
	import { basicSetup } from 'codemirror';
	import { onMount } from 'svelte';

	let { value, onupdate }: { value: string; onupdate: (value: string) => void } = $props();

	let element: HTMLDivElement;

	const theme = EditorView.baseTheme({
		'&': { height: '100%', 'max-height': '100%', width: '100%' }
	});

	onMount(() => {
		const view = new EditorView({
			doc: value,
			extensions: [basicSetup, theme, python()],
			parent: element,

			dispatchTransactions: (txs, view) => {
				view.update(txs);
				onupdate(view.state.doc.toString());
			}
		});

		return () => view?.destroy();
	});
</script>

<div class="h-full" style="height: 100%" id="editor" bind:this={element}></div>
