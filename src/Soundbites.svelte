<script>
    import {onMount} from 'svelte'
    export let pods = ''
    import Podlist from './Podlist.svelte'

    const mediaUrl = (url) => (url || '').split(/[?#]/, 1)[0]
    const isVideo = (url) => ['mp4', 'm4v', 'mov'].includes(mediaUrl(url).split('.').pop().toLowerCase())

    onMount( async() => {
        const url = './pod-get-soundbites.php'
        const res = await fetch(url)
        const data = res.ok ? await res.json() : []
        pods = (Array.isArray(data) ? data : []).map(({ feedId: id, episodeTitle: episodeTitle,enclosureUrl: enclosureUrl ,startTime: startTime, duration: duration, feedTitle: title }) => ({
  id,
  title,
  episodeTitle,
  enclosureUrl,
  startTime,
  duration,
}));
      //  console.log(pods)
    })
 
</script>

<!-- svelte-ignore missing-declaration -->
<!-- HTML Area -->
<div id="pods">
    <table width=100%>
        <tr>
            <th id="pod-th-center">Podcast Title</th>
            <th>Episode Title / Soundbite</th>
        </tr>
    {#each pods as pod}
    <tr>
    <td> <Podlist pod={pod} /></td>
    <td class="episodetitle">{pod.episodeTitle}<br />
            <!-- <audio or video controls> -->
             {#if isVideo(pod.enclosureUrl)}
            <!-- svelte-ignore a11y-media-has-caption -->
            <video controls>
                    <source
                            src="{mediaUrl(pod.enclosureUrl)}#t={pod.startTime},{pod.startTime + pod.duration}"
                            type="video/mp4" />
                    Your browser does not support the video element.
            </video>
            {:else}
            <!-- svelte-ignore a11y-media-has-caption -->
            <audio controls>
                    <source
                            src="{mediaUrl(pod.enclosureUrl)}#t={pod.startTime},{pod.startTime + pod.duration}"
                            type="audio/mpeg" />
                    Your browser does not support the audio element.
            </audio>
          {/if}
</td>
</tr>
    {/each}
</table>

</div>


<style>
    th{
        font-size: 2rem;
        font-weight: 900;
        text-align: left;
    }
    #pod-th-center{
        text-align:center;
    }
    .episodetitle{
                font-weight: 700;
                font-size: 1.5rem;
                text-align: left;
                padding-left: 10px;
                padding-top: 8px;
        }
</style>