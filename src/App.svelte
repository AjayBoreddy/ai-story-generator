<script>
  let apiKey = '';
  let genre = 'fantasy';
  let protagonist = '';
  let setting = '';
  let theme = '';
  let story = '';
  let loading = false;
  const genres = ['fantasy', 'sci-fi', 'mystery', 'romance', 'horror', 'adventure', 'literary fiction'];

  async function generateStory() {
    if (!apiKey) return;
    loading = true;
    story = '';
    const prompt = `Write a compelling short story (500-700 words) in the ${genre} genre.
Protagonist: ${protagonist || 'a mysterious wanderer'}
Setting: ${setting || 'an unknown land'}
Theme: ${theme || 'discovery and transformation'}
Make it vivid, emotionally resonant, with a satisfying arc. Start with a hook.`;

    const res = await fetch('https://api.anthropic.com/v1/messages', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json', 'x-api-key': apiKey, 'anthropic-version': '2023-06-01', 'anthropic-dangerous-direct-browser-access': 'true' },
      body: JSON.stringify({ model: 'claude-opus-4-6', max_tokens: 1500, messages: [{ role: 'user', content: prompt }] })
    });
    const data = await res.json();
    story = data.content[0].text;
    loading = false;
  }
</script>

<style>
  @import url('https://fonts.googleapis.com/css2?family=Crimson+Pro:ital,wght@0,400;0,600;1,400&family=Raleway:wght@400;600&display=swap');
  :global(body) { margin: 0; background: #1c1410; color: #e8dcc8; font-family: 'Crimson Pro', serif; }
  .app { min-height: 100vh; display: grid; grid-template-columns: 360px 1fr; }
  .sidebar { background: #231a12; border-right: 1px solid #3d2e20; padding: 40px 32px; display: flex; flex-direction: column; gap: 20px; }
  .sidebar h1 { font-family: 'Raleway', sans-serif; font-size: 1.3rem; letter-spacing: 3px; text-transform: uppercase; color: #c8956e; margin-bottom: 8px; }
  label { font-family: 'Raleway', sans-serif; font-size: 0.7rem; letter-spacing: 2px; text-transform: uppercase; color: #8a7060; display: block; margin-bottom: 6px; }
  input, select, textarea { width: 100%; background: #1c1410; border: 1px solid #3d2e20; color: #e8dcc8; padding: 10px 12px; font-family: 'Crimson Pro', serif; font-size: 1rem; border-radius: 4px; }
  select { cursor: pointer; }
  button { background: #c8956e; color: #1c1410; border: none; padding: 14px; font-family: 'Raleway', sans-serif; font-weight: 600; letter-spacing: 2px; text-transform: uppercase; font-size: 0.85rem; cursor: pointer; border-radius: 4px; margin-top: 8px; transition: background 0.2s; }
  button:hover { background: #d9a880; }
  .story-panel { padding: 60px; overflow-y: auto; }
  .story-text { font-size: 1.15rem; line-height: 1.9; max-width: 680px; white-space: pre-wrap; }
  .story-text::first-letter { font-size: 3.5rem; float: left; line-height: 0.8; margin: 8px 8px 0 0; color: #c8956e; }
  .placeholder { color: #5a4030; font-style: italic; font-size: 1.2rem; padding-top: 120px; text-align: center; }
  .loading-text { color: #c8956e; font-style: italic; font-size: 1.2rem; padding-top: 120px; text-align: center; }
</style>

<div class="app">
  <div class="sidebar">
    <h1>📖 Story Forge</h1>
    <div><label>API Key</label><input type="password" bind:value={apiKey} placeholder="sk-ant-..." /></div>
    <div><label>Genre</label>
      <select bind:value={genre}>
        {#each genres as g}<option value={g}>{g.charAt(0).toUpperCase() + g.slice(1)}</option>{/each}
      </select>
    </div>
    <div><label>Protagonist</label><input bind:value={protagonist} placeholder="e.g., a disgraced knight..." /></div>
    <div><label>Setting</label><input bind:value={setting} placeholder="e.g., a dying city on Mars..." /></div>
    <div><label>Theme</label><input bind:value={theme} placeholder="e.g., redemption..." /></div>
    <button on:click={generateStory} disabled={loading}>{loading ? 'Weaving your tale...' : 'Generate Story ✦'}</button>
  </div>
  <div class="story-panel">
    {#if loading}<div class="loading-text">✦ The tale is being woven...</div>
    {:else if story}<div class="story-text">{story}</div>
    {:else}<div class="placeholder">Set the stage, then let the AI weave your tale...</div>
    {/if}
  </div>
</div>
