<script lang="ts">
  import { formatEvent } from "$lib";
  import { onMount } from "svelte";

  $: iframeUrl = "";
  async function fetchUrl() {
    const resp = await fetch("http://localhost:3002/api/rill/iframe", {
      method: "POST",
      body: JSON.stringify({
        resource: "AdBids_canvas",
        type: "rill.runtime.v1.Canvas"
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
    url.searchParams.set("dynamic_height", "true");
    iframeUrl = url.toString();
  }

  let iframe: HTMLIFrameElement;

  onMount(() => {
    fetchUrl();
    window.addEventListener("message", formatEvent);

    window.addEventListener(
      "message",
      ({
        data: { method, params }
      }: {
        data: { method: string; params?: { width: number; height: number } };
      }) => {
        if (method !== "resized" || !iframe || !params?.height) return;
        iframe.style.height = `${params.height}px`;
      }
    );

    return () => {
      window.removeEventListener("message", formatEvent);
    };
  });
</script>

{#if iframeUrl}
  <iframe title="rill" src={iframeUrl} style="width:100%;height:300px;" bind:this={iframe}></iframe>
{/if}
