<script lang="ts">
    import { getI18n } from "$lib/i18n.svelte";

    const i18n = getI18n();
    const subtitle = "unofficial";
</script>

<span class="wordmark">
    <span>{i18n.t("brand_logo_text")}</span>
    <span class="subtitle" role="img" aria-label={subtitle} dir="ltr">
        {#each subtitle.split("") as character}
            <span>{character}</span>
        {/each}
    </span>
</span>

<style>
    .wordmark {
        display: grid;
        gap: 0.1em;
        line-height: 1;
        white-space: nowrap;
    }

    .subtitle {
        display: flex;
        justify-content: space-between;
        color: var(--wordmark-subtitle);
        font-size: 0.56em;
        font-weight: 650;
        letter-spacing: normal;
        white-space: pre;
    }
</style>
