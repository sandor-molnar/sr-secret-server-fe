<template>
  <section>
    <h2>Create Secret</h2>
    <form @submit.prevent="addSecret">
      <div>
        <label>Secret:</label>
        <input v-model="formData.secret" required/>
      </div>
      <div>
        <label>Expire After Views:</label>
        <input type="number" v-model.number="formData.expireAfterViews" min="1" required/>
      </div>
      <div>
        <label>Expire After (minutes):</label>
        <input type="number" v-model.number="formData.expireAfter" min="0" required/>
      </div>
      <button type="submit">Create</button>
    </form>

    <div v-if="secret">
      <h3>Secret Created!</h3>
      <p><strong>Hash:</strong> {{ secret.hash }}</p>
    </div>

    <div v-if="error">{{ error }}</div>
  </section>
</template>

<script>
export default {
  data() {
    return {
      formData: {secret: '', expireAfterViews: 1, expireAfter: 0},
      secret: null,
      error: ''
    };
  },
  methods: {
    async addSecret() {
      this.error = '';
      this.secret = null;

      try {
        const formData = new URLSearchParams();
        formData.append('secret', this.formData.secret);
        formData.append('expireAfterViews', this.formData.expireAfterViews);
        formData.append('expireAfter', this.formData.expireAfter);

        const res = await fetch('http://127.0.0.1:8000/v1/secret', {
          method: 'POST',
          headers: {
            'Accept': 'application/json',
            'Content-Type': 'application/x-www-form-urlencoded',
          },
          body: formData
        });

        if (!res.ok) {
          throw new Error('Failed to create secret');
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