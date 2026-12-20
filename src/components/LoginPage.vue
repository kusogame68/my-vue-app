<script setup>
import { ref } from "vue";
import axios from "axios";
import { state } from "../state.js";

const baseURL = "https://ec-course-api.hexschool.io/v2";

const data = ref({
    username: "",
    password: "",
});

const errorMsg = ref("");

const submit = async () => {
    if (!data.value.username || !data.value.password) return;

    try {
        const res = await axios.post(`${baseURL}/admin/signin`, data.value);
        const { expired, token } = res.data;

        document.cookie = `hexToken=${token}; path=/; expires=${new Date(expired).toUTCString()}`;
        axios.defaults.headers.common["Authorization"] = token;
        state.isLogin = true;
    } catch (err) {
        errorMsg.value = err.response?.data?.message ?? "登入失敗";
    }
};
</script>

<template>
    <div class="container">
        <div class="row py-3 vh-100 justify-content-center align-items-center">
            <div class="col-8">
                <h1 class="text-center fw-medium mb-3">登入</h1>
                <form @submit.prevent="submit">
                    <div class="form-floating mb-3">
                        <input
                            type="email"
                            class="form-control"
                            id="username"
                            placeholder="name@example.com"
                            aria-describedby="usernameHelp"
                            required
                            autofocus
                            v-model="data.username"
                        />
                        <label for="username" class="form-label">信箱</label>
                        <div id="usernameHelp" class="form-text">
                            We'll never share your username with anyone else.
                        </div>
                    </div>
                    <div class="form-floating mb-3">
                        <input
                            type="password"
                            class="form-control"
                            id="password"
                            placeholder="12345678"
                            required
                            v-model="data.password"
                        />
                        <label for="password" class="form-label">密碼</label>
                    </div>
                    <button type="submit" class="submit btn btn-primary w-100" @click="submit">
                        送出
                    </button>
                    <div v-if="errorMsg" class="text-danger text-center mt-3">{{ errorMsg }}</div>
                </form>
            </div>
        </div>
    </div>
</template>

<style lang="scss" scoped></style>
