<script setup>
import { onMounted, ref, toRaw, computed, watch } from "vue";
import { Swiper, SwiperSlide } from "swiper/vue";
import { Autoplay } from "swiper/modules";
import "swiper/css";
import axios from "axios";

const baseURL = import.meta.env.VITE_API_URL;
const apiPath = import.meta.env.VITE_API_PATH;
const prodURL = `${baseURL}/api/${apiPath}/admin/product`;

const modules = [Autoplay];

const products = ref([]);
const tempProduct = ref(null);
const isOpening = ref(false);
const isApiProcessing = ref(false);
const selectedCategory = ref("");
const filteredProducts = ref([]);

const errMessage = (err) => {
    if (err.response) console.log(err.response.status, err.response.data.message);
    else console.log("error:", err.message);
};

const getEmptyProduct = () => ({
    title: "",
    category: "",
    origin_price: 0,
    price: 0,
    unit: "",
    description: "",
    content: "",
    is_enabled: 1,
    imageUrl: "",
    imagesUrl: [],
});
const addProduct = ref(getEmptyProduct());

const edit = () => {
    addProduct.value = {
        ...getEmptyProduct(),
        ...structuredClone(toRaw(tempProduct.value)),
    };
    isOpening.value = true;
};

const open = () => {
    addProduct.value = getEmptyProduct();
    isOpening.value = true;
};

const cancel = () => {
    addProduct.value = getEmptyProduct();
    isOpening.value = false;
};

const baseProdMethod = async (callback) => {
    isApiProcessing.value = true;
    try {
        await callback?.();
        cancel();
        await getAllProd();
    } catch (err) {
        errMessage(err);
    } finally {
        isApiProcessing.value = false;
    }
};

const getAllProd = async () => {
    const res = await axios.get(`${prodURL}s/all`);
    products.value = Object.values(res.data.products);
};

const addProdMethod = async () => {
    addProduct.value.imagesUrl = addProduct.value.imagesUrl.filter((url) => url);
    await axios.post(prodURL, { data: addProduct.value });
};

const deleteProdMethod = async () => {
    const id = tempProduct.value.id;
    await axios.delete(`${prodURL}/${id}`);
    tempProduct.value = null;
};

const updateProdMethod = async () => {
    const id = addProduct.value.id;
    addProduct.value.imagesUrl = addProduct.value.imagesUrl.filter((url) => url);
    await axios.put(`${prodURL}/${id}`, { data: addProduct.value });
    tempProduct.value = addProduct.value;
};

// settings
onMounted(async () => {
    await baseProdMethod();
});

const categories = computed(() => {
    return [...new Set(products.value.map((item) => item.category))];
});

watch([selectedCategory, products], () => {
    filteredProducts.value = selectedCategory.value
        ? products.value.filter((item) => item.category === selectedCategory.value)
        : products.value;
});
</script>

<template>
    <main class="container border-bottom border-3">
        <div class="row py-3 justify-content-center">
            <div class="col-md-6 h-100">
                <div
                    class="d-flex flex-column flex-lg-row justify-content-between align-items-center"
                >
                    <h2>產品列表</h2>
                    <div class="d-flex align-items-center gap-2">
                        <label for="categories" class="text-nowrap">類別：</label>
                        <select
                            v-model="selectedCategory"
                            name="categories"
                            id="categories"
                            class="form-select me-3"
                        >
                            <option disabled>-select-</option>
                            <option value="">All</option>
                            <template v-for="(category, idx) in categories" :key="idx">
                                <option :value="category">{{ category }}</option>
                            </template>
                        </select>
                        <button type="button" class="btn btn-primary text-nowrap" @click="open">
                            新增產品
                        </button>
                    </div>
                </div>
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
                        <template v-for="(item, idx) in filteredProducts" :key="item.id">
                            <tr :data-product-id="item.id">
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
                        </template>
                    </tbody>
                </table>
                <p>目前有 {{ filteredProducts.length }} 項商品</p>
            </div>
            <div class="col-md-6 h-100">
                <div class="d-flex justify-content-between">
                    <h2>單一產品細節</h2>
                    <div v-if="tempProduct">
                        <button type="button" class="btn btn-primary me-2" @click="edit">
                            編輯產品
                        </button>
                        <button
                            type="button"
                            class="btn btn-danger"
                            @click="baseProdMethod(deleteProdMethod)"
                            :disabled="isApiProcessing"
                        >
                            刪除產品
                        </button>
                    </div>
                </div>
                <template v-if="tempProduct">
                    <div class="card mb-3 overflow-hidden">
                        <div class="row g-0">
                            <div class="col-md-5">
                                <swiper
                                    :key="tempProduct.id"
                                    :modules="modules"
                                    :autoplay="{ delay: 2000, disableOnInteraction: false }"
                                    :allow-touch-move="false"
                                    :loop="tempProduct.imagesUrl?.length > 0"
                                    class="product-swiper"
                                >
                                    <swiper-slide
                                        v-for="image in [
                                            tempProduct.imageUrl,
                                            ...(tempProduct.imagesUrl ?? []),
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
    </main>
    <section v-if="isOpening" class="container py-3">
        <div class="row">
            <div class="col">
                <h3>建立新產品</h3>
                <form
                    class="row"
                    @submit.prevent="
                        baseProdMethod(addProduct.id ? updateProdMethod : addProdMethod)
                    "
                >
                    <div class="col-md-4 mb-3">
                        <label for="prodImageUrl" class="form-label">圖片網址</label>
                        <input
                            class="form-control mb-3"
                            type="url"
                            id="prodImageUrl"
                            placeholder="請輸入圖片網址"
                            v-model.trim="addProduct.imageUrl"
                        />

                        <template v-for="(url, index) in addProduct.imagesUrl" :key="index">
                            <input
                                class="form-control mb-3"
                                type="url"
                                :id="`prodImagesUrl${index}`"
                                :placeholder="`請輸入副圖網址 ${index + 1}`"
                                v-model.trim="addProduct.imagesUrl[index]"
                            />
                        </template>

                        <button
                            type="button"
                            class="btn btn-outline-primary btn-sm d-block mx-auto"
                            @click="addProduct.imagesUrl.push('')"
                        >
                            新增副圖
                        </button>
                    </div>

                    <div class="col-md-8">
                        <div class="mb-3">
                            <label for="prodTitle" class="form-label">標題</label>
                            <input
                                type="text"
                                class="form-control"
                                id="prodTitle"
                                placeholder="請輸入標題"
                                v-model.trim="addProduct.title"
                            />
                        </div>
                        <div class="mb-3">
                            <label for="prodCategory" class="form-label">分類</label>
                            <input
                                type="text"
                                class="form-control"
                                id="prodCategory"
                                placeholder="請輸入分類"
                                v-model.trim="addProduct.category"
                            />
                        </div>
                        <div class="mb-3">
                            <label for="prodUnit" class="form-label">單位</label>
                            <input
                                type="text"
                                class="form-control"
                                id="prodUnit"
                                placeholder="請輸入單位"
                                v-model.trim="addProduct.unit"
                            />
                        </div>
                        <div class="mb-3">
                            <label for="prodOriginPrice" class="form-label">原價</label>
                            <input
                                type="number"
                                class="form-control"
                                id="prodOriginPrice"
                                placeholder="請輸入原價"
                                v-model.trim="addProduct.origin_price"
                                min="0"
                            />
                        </div>
                        <div class="mb-3">
                            <label for="prodPrice" class="form-label">售價</label>
                            <input
                                type="number"
                                class="form-control"
                                id="prodPrice"
                                placeholder="請輸入售價"
                                v-model.trim="addProduct.price"
                                min="0"
                            />
                        </div>
                        <div class="mb-3">
                            <label for="prodDescription" class="form-label">產品描述</label>
                            <textarea
                                class="form-control"
                                id="prodDescription"
                                rows="2"
                                placeholder="請輸入產品描述"
                                v-model.trim="addProduct.description"
                            ></textarea>
                        </div>
                        <div class="mb-3">
                            <label for="prodContent" class="form-label">說明內容</label>
                            <textarea
                                class="form-control"
                                id="prodContent"
                                rows="2"
                                placeholder="請輸入說明內容"
                                v-model.trim="addProduct.content"
                            ></textarea>
                        </div>
                        <div class="form-check">
                            <input
                                class="form-check-input"
                                type="checkbox"
                                v-model.trim="addProduct.is_enabled"
                                id="prodIsEnabled"
                                :true-value="1"
                                :false-value="0"
                            />
                            <label class="form-check-label" for="prodIsEnabled"> 是否啟用 </label>
                        </div>
                    </div>

                    <div class="d-flex justify-content-end gap-2">
                        <button type="button" class="btn btn-secondary" @click="cancel">
                            取消
                        </button>
                        <button type="submit" class="btn btn-primary" :disabled="isApiProcessing">
                            送出
                        </button>
                    </div>
                </form>
            </div>
        </div>
    </section>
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
