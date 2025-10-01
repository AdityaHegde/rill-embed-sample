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
    iframeUrl = url.toString();
  }

  onMount(() => {
    fetchUrl();
    window.addEventListener("message", formatEvent);
    return () => {
      window.removeEventListener("message", formatEvent);
    };
  });
</script>

{#if iframeUrl}
  <iframe title="rill" src={iframeUrl} style="width:100%;height:600px;"></iframe>
{/if}
