<script setup>
import { onMounted } from "vue";
import ProductList from "./components/ProductList.vue";
import LoginPage from "./components/LoginPage.vue";
import axios from "axios";
import { state } from "./state.js";

const baseURL = "https://ec-course-api.hexschool.io/v2";

const checkLogin = async () => {
    const tokenCookie = document.cookie
        .split("; ")
        .find((item) => item.startsWith("hexToken="))
        ?.split("=")[1];

    if (!tokenCookie) return;

    axios.defaults.headers.common["Authorization"] = tokenCookie;

    try {
        const res = await axios.post(`${baseURL}/api/user/check`);
        state.isLogin = res.data.success;
    } catch (err) {
        if (err.response) console.log(err.response.status, err.response.data.message);
        else console.log("error:", err.message);
    }
};

onMounted(async () => {
    await checkLogin();
});
</script>

<template>
    <main>
        <component :is="state.isLogin ? ProductList : LoginPage"></component>
    </main>
</template>

<style scoped></style>
