<script lang="ts">
    import { onMount } from "svelte";
    import "../app.css";
    import type { WeatherData } from "$lib/api";
    import { searchCurrentWeather, getApiBase } from "$lib/api";

    let query = "";
    let loading = false;
    let error: string | null = null;
    let result: WeatherData | null = null;

    let typingTimer: ReturnType<typeof setTimeout> | null = null;
    const debounceMs = 450;

    async function doSearch(q: string) {
        const trimmed = q.trim();
        if (!trimmed) {
            result = null;
            error = null;
            return;
        }
        loading = true;
        error = null;
        try {
            result = await searchCurrentWeather(trimmed);
        } catch (e: unknown) {
            result = null;
            error = e instanceof Error ? e.message : "Something went wrong.";
        } finally {
            loading = false;
        }
    }

    function handleInput(e: Event) {
        const v = (e.target as HTMLInputElement).value;
        query = v;
        // Debounced background search for a smoother UX
        if (typingTimer) clearTimeout(typingTimer);
        typingTimer = setTimeout(() => void doSearch(query), debounceMs);
    }

    function handleSubmit(e: Event) {
        e.preventDefault();
        if (typingTimer) clearTimeout(typingTimer);
        void doSearch(query);
    }

    let apiBase: string | null = null;
    onMount(() => {
        apiBase = getApiBase();
    });

    // Helper formatters
    function formatTempC(n: number) {
        return Number.isFinite(n) ? `${Math.round(n)}°C` : "—";
    }
    function formatWind(n?: number | null) {
        return n != null && Number.isFinite(n) ? `${Math.round(n)} km/h` : "—";
    }
    function formatHumidity(n?: number | null) {
        return n != null && Number.isFinite(n) ? `${Math.round(n)}%` : "—";
    }
</script>

<svelte:head>
    <title>Ocean Weather</title>
    <meta name="description" content="Search any city and view current weather with a clean modern UI." />
</svelte:head>

<div class="container">
    <header class="header">
        <div class="title">
            <span class="logo" aria-hidden="true">🌊</span>
            Ocean Weather
            <span class="title-badge">Professional</span>
        </div>
        {#if apiBase}
            <div class="muted" title="Using configured API base">API: Custom</div>
        {:else}
            <div class="muted" title="Fallback to Open‑Meteo (no key)">API: Open‑Meteo</div>
        {/if}
    </header>

    <section class="card hero">
        <form class="search" on:submit={handleSubmit} role="search" aria-label="Search city">
            <div class="row">
                <input
                    class="input"
                    name="q"
                    type="text"
                    placeholder="Search city e.g. London, Tokyo..."
                    autocomplete="off"
                    aria-label="City"
                    on:input={handleInput}
                    value={query}
                />
                <button class="btn" type="submit" aria-label="Search">
                    <span>Search</span>
                </button>
            </div>
            <p class="helper muted">Press Enter to search. Debounced auto‑search runs as you type.</p>
        </form>

        <div class="divider"></div>

        {#if loading}
            <div class="state">
                <div class="spinner" aria-hidden="true"></div>
                <div>
                    <div class="state-title">Fetching latest weather...</div>
                    <div class="muted loading-dots">Please wait</div>
                </div>
            </div>
        {:else if error}
            <div class="state error" role="alert">
                <div class="state-title">We hit a snag</div>
                <div class="muted">{error}</div>
            </div>
        {:else if result}
            <article class="weather">
                <div class="weather-header">
                    <div class="city">
                        <div class="city-name">{result.city}</div>
                        {#if result.country}<div class="city-country muted">{result.country}</div>{/if}
                    </div>
                    <div class="icon" aria-hidden="true">{result.icon}</div>
                </div>

                <div class="weather-main">
                    <div class="temp">{formatTempC(result.temperatureC)}</div>
                    <div class="summary">{result.condition}</div>
                </div>

                <div class="stats">
                    <div class="stat">
                        <div class="stat-label muted">Humidity</div>
                        <div class="stat-value">{formatHumidity(result.humidity)}</div>
                    </div>
                    <div class="stat">
                        <div class="stat-label muted">Wind</div>
                        <div class="stat-value">{formatWind(result.windKph)}</div>
                    </div>
                </div>
            </article>
        {:else}
            <div class="state empty">
                <div class="state-title">Search a city to get started</div>
                <div class="muted">Try "San Francisco", "Berlin", or "Sydney".</div>
            </div>
        {/if}
    </section>

    <footer class="muted footnote">
        Data provided by {apiBase ? "your configured API" : "Open‑Meteo"} · Built with SvelteKit
    </footer>
</div>

<style>
    .hero {
        padding: 20px;
        backdrop-filter: saturate(120%) blur(0px);
    }

    .search .helper {
        margin-top: 8px;
        font-size: 12px;
    }

    .state {
        display: flex;
        gap: 14px;
        align-items: center;
        padding: 8px 2px;
    }
    .state .state-title {
        font-weight: 700;
        letter-spacing: -0.01em;
    }
    .state.error {
        border-left: 3px solid var(--error);
        padding-left: 12px;
    }
    .state.empty {
        padding: 8px 2px;
    }

    .spinner {
        width: 22px;
        height: 22px;
        border-radius: 50%;
        border: 3px solid rgba(37, 99, 235, 0.2);
        border-top-color: var(--primary);
        animation: spin 0.9s linear infinite;
    }
    @keyframes spin { to { transform: rotate(360deg); } }

    .weather {
        display: grid;
        gap: 14px;
    }

    .weather-header {
        display: flex;
        align-items: center;
        justify-content: space-between;
    }
    .city-name {
        font-size: 20px;
        font-weight: 800;
        letter-spacing: -0.02em;
        color: var(--text);
    }
    .city-country {
        font-size: 12px;
        margin-top: 2px;
    }
    .icon {
        font-size: 32px;
        filter: drop-shadow(0 2px 4px rgba(0,0,0,0.15));
    }

    .weather-main {
        display: flex;
        align-items: baseline;
        gap: 14px;
    }
    .temp {
        font-size: 40px;
        font-weight: 800;
        letter-spacing: -0.03em;
        color: var(--primary-600);
        text-shadow: 0 1px 0 rgba(255,255,255,0.6);
    }
    .summary {
        font-size: 16px;
        font-weight: 600;
        color: var(--text);
        background: linear-gradient(90deg, rgba(37,99,235,0.08), rgba(245,158,11,0.10));
        padding: 6px 10px;
        border-radius: 999px;
        border: 1px solid rgba(17,24,39,0.06);
    }

    .stats {
        display: grid;
        grid-template-columns: repeat(2, minmax(0, 1fr));
        gap: 12px;
    }
    .stat {
        background: linear-gradient(180deg, #fff, #fafafa);
        border: 1px solid rgba(17,24,39,0.06);
        border-radius: 12px;
        padding: 12px;
        box-shadow: var(--shadow-sm);
    }
    .stat-label { font-size: 12px; margin-bottom: 6px; }
    .stat-value { font-size: 16px; font-weight: 700; }

    .footnote {
        margin-top: 14px;
        text-align: center;
        font-size: 12px;
    }

    /* Responsive tweaks */
    @media (min-width: 640px) {
        .hero { padding: 24px; }
        .title { font-size: 30px; }
        .temp { font-size: 48px; }
        .icon { font-size: 36px; }
    }
</style>
