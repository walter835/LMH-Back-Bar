# Example

```
<script lang="ts">
    import BackBar from '$lib/BackBar.svelte';

    function handleBackClick() {
        alert('Back button clicked');
    }
</script>

<style>
  :global(body) {
    margin: 0;
    background: #000;
    color: #fff;
  }

  .screen {
    min-height: 100vh;
    background: #000;
    display: flex;
    align-items: center;
    justify-content: center;
  }
</style>

<div class="screen">
    <BackBar webpageName="My Webpage" barWidth="600px" onBackClick={handleBackClick}/>
</div>
```
