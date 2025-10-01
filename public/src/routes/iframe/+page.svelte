<script lang="ts">
  import { formatEvent } from "$lib";
  import { onMount } from "svelte";

  $: iframeUrl = "";
  async function fetchUrl() {
    const resp = await fetch("http://localhost:3002/api/rill/iframe", {
      method: "POST",
      body: JSON.stringify({
        resource: "AdBids_metrics_explore"
      }),
      headers: {
        "Content-Type": "application/json"
      },
      mode: "cors"
    });
    const urlResp = await resp.json();
    const url = new URL(urlResp.iframeSrc);
    url.searchParams.set("navigation", "true");
    url.searchParams.set("tr", "P7D");
    url.searchParams.set("grain", "hour");
    iframeUrl = url.toString();
  }

  let iframe: HTMLIFrameElement;

  function onApplyTimeRange() {
    const targetOrigin = new URL(iframeUrl).origin;
    iframe.contentWindow?.postMessage(
      {
        method: "setState",
        params: "tr=P4D&grain=hour"
      },
      targetOrigin
    );
  }

  onMount(() => {
    fetchUrl();
    window.addEventListener("message", formatEvent);
    return () => {
      window.removeEventListener("message", formatEvent);
    };
  });
</script>

<div style="display: inline-block;width: 100%;">
  <button on:click={onApplyTimeRange}>Apply time range</button>
</div>

{#if iframeUrl}
  <iframe title="rill" src={iframeUrl} style="width:100%;height:1200px;" bind:this={iframe}
  ></iframe>
{/if}
