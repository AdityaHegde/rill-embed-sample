<script lang="ts">
	import { onMount } from 'svelte';

	$: iframeUrl = ""
	async function fetchUrl() {
		const resp = await fetch("http://localhost:3002/api/rill/iframe", {
			method: "POST",
			body: JSON.stringify({
				resource: "AdBids_canvas_explore",
				type: "rill.runtime.v1.Canvas"
			}),
			headers: {
				"Content-Type": "application/json",
			},
			mode: "cors"
		})
		const urlResp = await resp.json()
		const url = new URL(urlResp.iframeSrc);
		iframeUrl = url.toString();
	}

	onMount(() => {
		fetchUrl();
		const listener = (event) => {
			console.log(event.data);
		}
		window.addEventListener("message", listener);
		return () => {
			window.removeEventListener("message", listener);
		}
	})
</script>

{#if iframeUrl}
	<iframe title="rill" src={iframeUrl} style="width:100%;height:1200px;" ></iframe>
{/if}
