<script lang="ts">
    interface Props {
        webpageName: string;
        barWidth?: string;
        onBackClick: () => void;
    }
    let { webpageName, barWidth = '500px', onBackClick }: Props = $props();
</script>

<style>
    .rectangle {
        width: calc(var(--bar-width) * 1.3);
        min-height: 46.8px;
        background-color: #fff;
        color: #000;
        display: flex;
        align-items: center;
        padding: 0 15.6px;
        box-sizing: border-box;
        font-family: sans-serif;
        gap: 10.4px;
        font-size: 1.3em;
    }

    .back-group {
        display: flex;
        align-items: center;
        gap: 7.8px;
        color: rgb(144, 201, 0);
        font-weight: 600;
    }

    .arrow {
        font-size: 20.8px;
        line-height: 1;
    }

    .back-button {
        padding: 2.6px 10.4px;
        font-size: 15.6px;
        text-transform: uppercase;
        letter-spacing: 0.04em;
        position: relative;
        top: 1.5px;
        cursor: pointer;
    }

    .separator {
        color: #666;
        margin: 0 5.2px;
    }
</style>

<div class="rectangle" style="--bar-width: {barWidth};">
    <div class="back-group">
        <span class="arrow">←</span>
        <span class="back-button" on:click={onBackClick}>BACK</span>
    </div>
    <span class="separator">|</span>
    <span>{webpageName}</span>
</div>
