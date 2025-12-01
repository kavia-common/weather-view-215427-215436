<script lang="ts">
    import "../app.css";
    let { children } = $props();
</script>

<main>
    {@render children()}
</main>

<style>
    main {
        min-height: 100vh;
        display: flex;
        align-items: flex-start;
        justify-content: center;
        padding-top: 8vh;
        padding-bottom: 6vh;
    }
</style>
