<script setup>
import { ref } from "vue";
import { Swiper, SwiperSlide } from "swiper/vue";
import { Autoplay } from "swiper/modules";
import "swiper/css";
import axios from "axios";

const baseURL = "https://ec-course-api.hexschool.io/v2";
const apiPath = "kusogame68";

const modules = [Autoplay];

const products = ref([]);

const getAllProd = async () => {
    try {
        const res = await axios.get(`${baseURL}/api/${apiPath}/admin/products`);
        console.log(res);
        products.value = res.data.products;
    } catch (err) {
        if (err.response) console.log(err.response.status, err.response.data.message);
        else console.log("error:", err.message);
    }
};

getAllProd();

const tempProduct = ref(null);
</script>

<template>
    <div class="container">
        <div class="row py-3 vh-100 justify-content-center align-items-center">
            <div class="col-md-6">
                <h2>產品列表</h2>
                <table class="table table-striped table-hover text-center align-middle">
                    <thead>
                        <tr>
                            <th scope="col">No.</th>
                            <th scope="col">產品名稱</th>
                            <th scope="col">原價</th>
                            <th scope="col">售價</th>
                            <th scope="col">是否啟用</th>
                            <th scope="col">查看明細</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr v-for="(item, idx) in products" :key="item.id">
                            <th scope="row" class="text-secondary">{{ idx + 1 }}</th>
                            <th class="text-start">{{ item.title }}</th>
                            <td class="text-end">{{ item.origin_price.toLocaleString() }}</td>
                            <td class="text-end">{{ item.price.toLocaleString() }}</td>
                            <td v-if="item.is_enabled" class="text-success">已啟用</td>
                            <td v-else>未啟用</td>
                            <td>
                                <button
                                    type="button"
                                    class="btn btn-primary"
                                    @click="tempProduct = item"
                                >
                                    查看細節
                                </button>
                            </td>
                        </tr>
                    </tbody>
                </table>
                <p>目前有 {{ products.length }} 項商品</p>
            </div>
            <div class="col-md-6">
                <h2>單一產品細節</h2>
                <template v-if="tempProduct">
                    <div class="card mb-3 overflow-hidden">
                        <div class="row g-0">
                            <div class="col-md-5">
                                <swiper
                                    :key="tempProduct.id"
                                    :modules="modules"
                                    :autoplay="{ delay: 2000, disableOnInteraction: false }"
                                    :allow-touch-move="false"
                                    :loop="tempProduct.imagesUrl.length > 0"
                                    class="product-swiper"
                                >
                                    <swiper-slide
                                        v-for="image in [
                                            tempProduct.imageUrl,
                                            ...tempProduct.imagesUrl,
                                        ]"
                                        :key="image"
                                    >
                                        <img :src="image" class="product-img" alt="商品圖" />
                                    </swiper-slide>
                                </swiper>
                            </div>
                            <div class="col-md-7 d-flex flex-column justify-content-center">
                                <div>
                                    <div class="card-body">
                                        <h5 class="card-title">
                                            {{ tempProduct.title }}
                                            <span class="badge rounded-pill bg-primary ms-2">{{
                                                tempProduct.category
                                            }}</span>
                                        </h5>
                                    </div>
                                    <ul class="list-group list-group-flush">
                                        <li class="list-group-item">
                                            商品描述：{{ tempProduct.description }}
                                        </li>
                                        <li class="list-group-item">
                                            商品內容：{{ tempProduct.content }}
                                        </li>
                                        <li class="list-group-item">
                                            <span class="fs-5 text-danger fw-bold">{{
                                                tempProduct.price
                                            }}</span>
                                            <del class="text-secondary ms-2">{{
                                                tempProduct.origin_price
                                            }}</del>
                                            元 / {{ tempProduct.unit }}
                                        </li>
                                    </ul>
                                </div>
                            </div>
                        </div>
                    </div>
                </template>
                <div v-else class="alert alert-secondary" role="alert">請選擇一個商品查看</div>
            </div>
        </div>
    </div>
</template>

<style lang="scss" scoped>
.product-swiper {
    height: 100%;
    max-height: 300px;
}
.product-img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}
</style>
