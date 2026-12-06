<script>
        export let pod = {};
        export let podcastinfo = {};
        export let episodes = "";
        import Modal from "./Modal.svelte";
        let modal;

        const mediaPath = (url) => (url || "").split(/[?#]/, 1)[0];
        const mediaUrl = (url) => {
                const [base, ...hash] = (url || "").split("#");
                return base.split("?", 1)[0] + (hash.length ? "#" + hash.join("#") : "");
        };
        const htmlToText = (html) =>
                new DOMParser().parseFromString(html || "", "text/html").body.textContent;
        const isVideo = (url, type) => {
                const t = (type || "").toLowerCase();
                if (t.startsWith("video/")) return true;
                if (t.startsWith("audio/")) return false;
                return ["mp4", "m4v", "mov"].includes(mediaPath(url).split(".").pop().toLowerCase());
        };

        async function getPodcastInfo() {
                const url =
                        "./pod-get-feedid.php?id=" +
                        encodeURIComponent(pod.id);
               // console.log(url);
                const res = await fetch(url);
                podcastinfo = res.ok ? (await res.json()) || {} : {};
            //    console.log(podcastinfo)
        }
        async function getEpisodes() {
                const url =
                        "./pod-get-episodes-feedid.php?id=" +
                        encodeURIComponent(pod.id);
                const res = await fetch(url);
                const data = res.ok ? await res.json() : [];
                episodes = Array.isArray(data) ? data : [];
             //   console.log(episodes);
        }
        function modalpodcast() {
                modal.show();
                getPodcastInfo();
                getEpisodes();
        }
</script>

<style>
        .modaldiv {
                font-size: 1.2rem;
                text-align: left;
                display: grid;
                grid-template-columns: auto 310px;
                grid-template-rows: auto auto;
                grid-column-gap: 10px;
                grid-template-areas: "modalleft modalright" "modalepisodes modalepisodes";
        }
        .modalleft {
                grid-area: modalleft;
        }
        .modalright {
                grid-area: modalright;
                text-align: center;
        }
        .modalepisodes {
                grid-area: modalepisodes;
        }
        .podtitle{
                font-weight: 700;
                font-size: 1.25rem;      
                margin-left: 10px;
                margin-right: 10px;
        }
        .podtitlelink{
                font-weight: 700;
                font-size: 1.25rem;  
        }


</style>


<Modal bind:this={modal}>
        <div class="modaldiv">
                <div class="modalleft">
                        {#if podcastinfo.link}
                        <span class="podtitle">Podcast Name:</span><a class="podtitlelink" href="{podcastinfo.link}" target="_blank" rel="noopener noreferrer">{podcastinfo.title}</a><br />
                        {:else}
                        <span class="podtitle">Podcast Name:</span><span class="podtitlelink">{podcastinfo.title}</span><br />
                        {/if}
                        <span class="podtitle">Author: </span>{podcastinfo.author}<br />
                        <span class="podtitle">Desc:</span>{podcastinfo.description}<br />
                        <span class="podtitle">RSS Feed: </span><a class="podtitlelink" href="{podcastinfo.url}" target="_blank" rel="noopener noreferrer">Subscribe</a>
                </div>
                <div class="modalright">
                        <img    src={podcastinfo.artwork}
                                alt="podcast artwork"
                                width="300px" /><br />
                </div>
                <div class="modalepisodes">
                        <span class="podtitle">Episodes:</span><br />
                        <table>
                        {#each episodes as episode}
                                <tr>   <td>    <span class="podtitle">{episode.title}</span>
                                <span class="podtitle">Published Date: </span>{episode.datePublishedPretty}<br />
                                {htmlToText(episode.description)}<br />
                                </td>
                                <!-- svelte-ignore a11y-media-has-caption -->
                                <td>
                                <!-- <audio or video controls> -->
                                {#if isVideo(episode.enclosureUrl, episode.enclosureType)}
                                <video controls>
                                        <source
                                                src="{mediaUrl(episode.enclosureUrl)}"
                                                type="video/mp4" />
                                        Your browser does not support the video element.
                                </video>
                                {:else}
                                <audio controls>
                                        <source
                                                src="{mediaUrl(episode.enclosureUrl)}"
                                                type="audio/mpeg" />
                                        Your browser does not support the audio element.
                                </audio>
                              {/if}
                              </td>
                        </tr>
                        {/each}
                        </table>
                </div>
        </div>
</Modal>
<!-- Table is created in Soundbites  -->
<button title="Click to see Podcast Info" on:click={() => modalpodcast()}>{pod.title} </button>