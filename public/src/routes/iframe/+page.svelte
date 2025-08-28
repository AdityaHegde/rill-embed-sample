<script lang="ts">
	import { onMount } from 'svelte';

	$: iframeUrl = ""
	async function fetchUrl() {
		const resp = await fetch("http://localhost:3002/api/rill/iframe", {
			method: "POST",
			body: JSON.stringify({
		    resource: "AdBids_metrics_explore",
			}),
			headers: {
				"Content-Type": "application/json",
			},
			mode: "cors"
		})
		const urlResp = await resp.json()
		const url = new URL(urlResp.iframeSrc);
    url.searchParams.set("navigation", "true");
    url.searchParams.set("tr", "P7D");
    url.searchParams.set("grain", "hour");
		iframeUrl = url.toString();
	}

	let iframe: HTMLIFrameElement;

	function onApplyTimeRange() {
		const url = new URL(iframe.src);
		url.searchParams.set("tr", "P4D");
		url.searchParams.set("grain", "hour");
		iframe.src = url.toString();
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

<div style="display: inline-block;width: 100%;">
	<button on:click={onApplyTimeRange}>Apply time range</button>
</div>

{#if iframeUrl}
	<iframe title="rill" src={iframeUrl} style="width:100%;height:1200px;" bind:this={iframe} ></iframe>
{/if}
