<template>
  <section>
    <h2>Get Secret By Hash</h2>
    <form @submit.prevent="getSecretByHash">
      <div>
        <label>Hash:</label>
        <input v-model="formData.hash" required/>
      </div>
      <button type="submit">Load</button>
    </form>

    <div v-if="secret">
      <p><strong>hash:</strong> {{ secret.hash }}</p>
      <p><strong>Secret Text:</strong> {{ secret.secretText }}</p>
      <p><strong>Created At:</strong> {{ secret.createdAt }}</p>
      <p><strong>Expires At:</strong> {{ secret.expiresAt }}</p>
      <p><strong>Remaining Views:</strong> {{ secret.remainingViews }}</p>
    </div>

    <div v-if="error">{{ error }}</div>
  </section>
</template>

<script>
export default {
  data() {
    return {
      formData: {hash: ''},
      secret: null,
      error: ''
    };
  },
  methods: {
    async getSecretByHash() {
      this.error = '';
      this.secret = null;

      try {
        const res = await fetch(`http://127.0.0.1:8000/v1/secret/${this.formData.hash}`, {
          method: 'GET',
          headers: {
            'Accept': 'application/json',
          },
        });

        if (!res.ok) {
          throw new Error('Failed to load secret');
        }

        this.secret = await res.json();
      } catch (e) {
        this.error = e.message;
      }
    }
  }
};
</script>

<style scoped>
input {
  margin: 5px;
}
</style>