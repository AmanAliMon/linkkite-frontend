<script>
  import { onMount } from "svelte";
  import { goto } from "$app/navigation";
  import api from "$lib/axios.js";

  let user = null;
  let loading = true;

  onMount(async () => {
    const token = sessionStorage.getItem("token");

    if (!token) {
      goto("/login");
      return;
    }

    try {
                // Getting the user data from backend
        const res = await api.get(`/user`);
      user = res.data;
    } catch (err) {
      console.error("API error:", err);
      goto("/login");
    } finally {
      loading = false;
    }
  });
</script>

{#if loading}
  <p>Loading...</p>
{:else if user}
  <h1>Welcome, {user.name}</h1>
  <p>Email: {user.email}</p>
  <p>This is your dashboard content.</p>
{:else}
  <p>No user data found.</p>
{/if}