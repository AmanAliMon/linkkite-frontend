<script>
import '../../app.css'
import { goto } from "$app/navigation";
  import api from "$lib/axios.js";

  let email = "";
  let password = "";
  let error = "";
  let loading = false;

  async function handleLogin() {
    error = "";
    loading = true;

    try {
      const res = await api.post("/auth/login", { email, password });

      if (res.data.success) {
        
        localStorage.setItem("token", res.data.token);
        goto("/"); // TODO dashoard pr redirect krdayngay
      } else {
        error = "Invalid login.";
      }
    } catch (err) {
      console.error("Login error:", err);
      error = err.response?.data?.error || "Something went wrong.";
    } finally {
      loading = false;
    }
  }
</script>

<div class="login-container">
  <h1>Login</h1>
  {#if error}<p class="error">{error}</p>{/if}

  <form on:submit|preventDefault={handleLogin}>
    <input type="email" placeholder="Email" class="border-red-500" bind:value={email} required />
    <input type="password" placeholder="Password" bind:value={password} required />
    <button type="submit" disabled={loading}>
      {#if loading}Logging in...{/if}
      {#if !loading}Login{/if}
    </button>
  </form>
</div>
