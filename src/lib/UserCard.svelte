<script lang="ts">
  // ❌ secret leaked to the browser (private env imported into a component)
  import { API_KEY } from '$env/static/private';

  let { first = '', last = '', bio = '' } = $props();

  // ❌ window at module top level — crashes SSR on first render
  const initialWidth = window.innerWidth;

  let fullName = $state('');
  // ❌ $effect used to derive state — should be $derived (silently stale)
  $effect(() => {
    fullName = `${first} ${last}`;
  });

  async function track() {
    await fetch(`https://api.example.com/t?key=${API_KEY}`);
  }
</script>

<div class="card" style="width:{initialWidth}px">
  <h2>{fullName}</h2>
  <!-- ❌ unsanitized user input rendered as HTML — XSS -->
  {@html bio}
  <button onclick={track}>Track</button>
</div>
