<script setup>
import { ref } from 'vue'
import { Swiper, SwiperSlide } from 'swiper/vue'
import { Autoplay } from 'swiper/modules'
import 'swiper/css'

const modules = [Autoplay]

const products = ref([
  {
    category: "甜甜圈",
    content: "尺寸：14x14cm",
    description: "濃郁的草莓風味，中心填入滑順不膩口的卡士達內餡，帶來滿滿幸福感！",
    id: "-L9tH8jxVb2Ka_DYPwng",
    is_enabled: 1,
    origin_price: 150,
    price: 99,
    title: "草莓莓果夾心圈",
    unit: "個",
    num: 10,
    imageUrl: "https://images.unsplash.com/photo-1583182332473-b31ba08929c8?ixid=MnwxMjA3fDB8MHxzZWFyY2h8NzR8fGRvbnV0fGVufDB8fDB8fA%3D%3D&ixlib=rb-1.2.1&auto=format&fit=crop&w=700&q=60",
    imagesUrl: [
      "https://images.unsplash.com/photo-1626094309830-abbb0c99da4a?ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&ixlib=rb-1.2.1&auto=format&fit=crop&w=2832&q=80",
      "https://images.unsplash.com/photo-1559656914-a30970c1affd?ixid=MnwxMjA3fDB8MHxzZWFyY2h8MTY0fHxkb251dHxlbnwwfHwwfHw%3D&ixlib=rb-1.2.1&auto=format&fit=crop&w=700&q=60"
    ]
  },
  {
    category: "蛋糕",
    content: "尺寸：6寸",
    description: "蜜蜂蜜蛋糕，夾層夾上酸酸甜甜的檸檬餡，清爽可口的滋味讓人口水直流！",
    id: "-McJ-VvcwfN1_Ye_NtVA",
    is_enabled: 1,
    origin_price: 1000,
    price: 900,
    title: "蜂蜜檸檬蛋糕",
    unit: "個",
    num: 1,
    imageUrl: "https://images.unsplash.com/photo-1627834377411-8da5f4f09de8?ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&ixlib=rb-1.2.1&auto=format&fit=crop&w=1001&q=80",
    imagesUrl: [
      "https://images.unsplash.com/photo-1618888007540-2bdead974bbb?ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&ixlib=rb-1.2.1&auto=format&fit=crop&w=987&q=80",
    ]
  },
  {
    category: "蛋糕",
    content: "尺寸：6寸",
    description: "法式煎薄餅加上濃郁可可醬，呈現經典的美味及口感。",
    id: "-McJ-VyqaFlLzUMmpPpm",
    is_enabled: 1,
    origin_price: 700,
    price: 600,
    title: "暗黑千層",
    unit: "個",
    num: 15,
    imageUrl: "https://images.unsplash.com/photo-1505253149613-112d21d9f6a9?ixid=MnwxMjA3fDB8MHxzZWFyY2h8NDZ8fGNha2V8ZW58MHx8MHx8&ixlib=rb-1.2.1&auto=format&fit=crop&w=700&q=60",
    imagesUrl: [
      "https://images.unsplash.com/flagged/photo-1557234985-425e10c9d7f1?ixid=MnwxMjA3fDB8MHxzZWFyY2h8MTA5fHxjYWtlfGVufDB8fDB8fA%3D%3D&ixlib=rb-1.2.1&auto=format&fit=crop&w=700&q=60",
      "https://images.unsplash.com/photo-1540337706094-da10342c93d8?ixid=MnwxMjA3fDB8MHxzZWFyY2h8NDR8fGNha2V8ZW58MHx8MHx8&ixlib=rb-1.2.1&auto=format&fit=crop&w=700&q=60"
    ]
  }
])

const tempProduct = ref(null)
</script>

<template>
  <div class="container">
    <div class="row py-3">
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
            <tr v-for="item, idx in products" :key="item.id">
              <th scope="row" class="text-secondary">{{ idx + 1 }}</th>
              <th class="text-start">{{ item.title }}</th>
              <td class="text-end">{{ item.origin_price.toLocaleString() }}</td>
              <td class="text-end">{{ item.price.toLocaleString() }}</td>
              <td v-if="item.is_enabled" class="text-success">
                已啟用
              </td>
              <td v-else>
                未啟用
              </td>
              <td>
                <button type="button" class="btn btn-primary" @click="tempProduct = item">查看細節</button>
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
                  :loop="tempProduct.imagesUrl.length > 1"
                  class="product-swiper"
                >
                  <swiper-slide v-for="image in tempProduct.imagesUrl" :key="image">
                    <img :src="image" class="product-img" alt="商品圖">
                  </swiper-slide>
                </swiper>
              </div>
              <div class="col-md-7 d-flex flex-column justify-content-center">
                <div>
                  <div class="card-body">
                    <h5 class="card-title">
                      {{ tempProduct.title }}
                      <span class="badge rounded-pill bg-primary ms-2">{{ tempProduct.category }}</span>
                    </h5>
                  </div>
                  <ul class="list-group list-group-flush">
                    <li class="list-group-item">商品描述：{{ tempProduct.description }}</li>
                    <li class="list-group-item">商品內容：{{ tempProduct.content }}</li>
                    <li class="list-group-item">
                      <span class="fs-5 text-danger fw-bold">{{ tempProduct.price }}</span>
                      <del class="text-secondary ms-2">{{ tempProduct.origin_price }}</del>
                      元 / {{ tempProduct.unit }}
                    </li>
                  </ul>
                </div>
              </div>
            </div>
          </div>
        </template>
        <div v-else class="alert alert-secondary" role="alert">
          請選擇一個商品查看
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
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