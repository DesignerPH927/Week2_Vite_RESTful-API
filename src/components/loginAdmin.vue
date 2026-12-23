<!-- 邏輯 -->
<script setup>
// 引入 vue, axios
import { ref, onMounted } from 'vue';
import axios from 'axios';
// 解構取出環境變數
const { VITE_URL, VITE_PATH } = import.meta.env;

// 登入頁
// 資料
const user = ref({
  username: '',
  password: '',
});
const isAuth = ref(false); // login 切換 產品
// 方法 - reset
const reset = () => {
  user.value.username = '';
  user.value.password = '';
};
// 方法 - login
const loginAdmin = async () => {
  try {
    const res = await axios.post(`${VITE_URL}/admin/signin`, user.value);
    // 使用『解構』取出 token、expired
    const { token, expired } = res.data;
    // 將 token、expired 存入 cookie 中
    document.cookie = `zackhsun=${token}; expires=${new Date(expired)}`;
    isAuth.value = true;
    reset();    
    console.log('登入OK', res);
  } catch (err) {
    console.log('失敗', err.response.data.message);
  }
};

// -------------------------------------------------------

// 產品頁
// 資料
const remoteProducts = ref(null);
const temp = ref({});

// 方法 - 驗證
const checkAdmin = async () => {
  try {
    // 從 cookie 中取出 token
    const token = document.cookie.replace(
      /(?:(?:^|.*;\s*)zackhsun\s*\=\s*([^;]*).*$)|^.*$/,
      '$1'
    );   
    // 將 token 存入 axios 的 default 中
    axios.defaults.headers.common['Authorization'] = token;

    // 驗證
    const res = await axios.post(`${VITE_URL}/api/user/check`);
    console.log('驗證ok', res);
  } catch (err) {
    console.log('失敗', err.response.data.message);
  }
};
// 方法 - 取遠端資料
const getProducts = async () => {
  try {
    const res = await axios(`${VITE_URL}/api/${VITE_PATH}/admin/products`);
    remoteProducts.value = res.data.products;
    console.log('已取得遠端資料', res);
  } catch (err) {
    console.log('失敗', err.response.data.message);
  }
};
// 方法 - 明細按鈕
const detailBtn = (item) => {
  temp.value = { ...item };
};
// 方法 - 清空清單
const delAllItems = () => {
  temp.value = {};
};
// 方法 - 登出
const logout = async () => {
  try {
    // 將 token 刪除
    document.cookie = `zackhsun=; expires=${new Date(0).toGMTString()}`;
    const res = await axios.post(`${VITE_URL}/logout`);
    delete axios.defaults.headers.common['Authorization'];
    isAuth.value = false
    remoteProducts.value = null;
    temp.value = {};
    console.log('登出OK', res);    
  } catch (err) {
    console.log('失敗', err.response.data.message);
  }
};
// 生命週期
onMounted(() => {
  checkAdmin();
  getProducts();
});
</script>

<!-- 渲染 -->
<template>
  <div v-if="!isAuth" class="wrap">
    <!-- 登入區 -->
    <div class="card border border-primary">
      <div class="card-header">
        <h5 class="fw-bold mb-0 text-center text-primary">Admin</h5>
      </div>
      <div class="card-body">
        <div class="mb-3">
          <div class="form-floating">
            <!-- autocomplete="off"：不顯示過去已輸入過的帳號 -->
            <input
              type="email"
              class="form-control"
              placeholder="address"
              id="email"
              autocomplete="off"
              v-model.trim.lazy="user.username"
            />
            <label for="email" class="form-label text-primary"
              >Email address</label
            >
          </div>
        </div>
        <div class="mb-3">
          <div class="form-floating">
            <input
              type="password"
              class="form-control"
              placeholder="password"
              id="password"
              v-model.trim.lazy="user.password"
            />
            <label for="password" class="form-label text-primary">
              Password
            </label>
          </div>
        </div>
        <div class="d-flex gap-2">
          <button
            class="btn btn-outline-secondary w-100 fw-bold"
            type="button"
            @click="reset"
          >
            Reset
          </button>
          <button
            class="btn btn-primary w-100 fw-bold"
            type="button"
            @click="loginAdmin"
          >
            Enter
          </button>
        </div>
      </div>
    </div>
  </div>
  <!-- 產品區 -->
  <div v-else class="container">
    <div class="row py-3 g-3">
      <div class="col-md-6">
        <h4 class="fw-bold">產品列表</h4>
        <div class="table-responsive">
          <table class="table align-middle text-nowrap">
            <thead>
              <tr>
                <th>產品名稱</th>
                <th>原價</th>
                <th>售價</th>
                <th>是否啟用</th>
                <th>查看細節</th>
              </tr>
            </thead>
            <tbody>
              <template v-if="remoteProducts">
                <tr v-for="item in remoteProducts" :key="item.id">
                  <td>{{ item.title }}</td>
                  <td>{{ item.origin_price }}</td>
                  <td>{{ item.price }}</td>
                  <td>
                    <span v-if="item.is_enabled" class="text-success">
                      啟用
                    </span>
                    <span v-else class="text-danger"> 未啟用 </span>
                  </td>
                  <td>
                    <button
                      class="btn btn-primary btn-sm"
                      type="button"
                      @click="detailBtn(item)"
                    >
                      查看細節
                    </button>
                  </td>
                </tr>
              </template>
            </tbody>
          </table>
          <div
            v-if="remoteProducts"
            class="d-flex justify-content-between align-items-center"
          >
            <p class="mb-0 fw-bold">
              目前有 {{ remoteProducts.length }} 項產品
            </p>
            <div class="d-flex gap-2">
              <button
                class="btn btn-outline-secondary"
                type="button"
                @click="logout"
              >
                <i class="bi bi-door-open-fill"></i>
              </button>
              <button
                class="btn btn-sm btn-outline-danger"
                type="button"
                @click="delAllItems"
              >
                刪除品項
              </button>
            </div>
          </div>
        </div>
      </div>
      <div class="col-md-6">
        <h4 class="fw-bold">單一產品細節</h4>
        <template v-if="temp.id">
          <div class="card mb-3">
            <img
              :src="temp.imageUrl"
              class="card-img-top primary-image"
              alt="主圖"
            />
            <div class="card-body">
              <h5 class="card-title">
                {{ temp.title }}
                <span class="badge bg-primary ms-2">
                  {{ temp.category }}
                </span>
              </h5>
              <p class="card-text">
                商品描述：
                {{ temp.description }}
              </p>
              <p class="card-text">
                商品內容：
                {{ temp.content }}
              </p>
              <div class="d-flex">
                <p class="card-text me-2">{{ temp.price }}</p>
                <p class="card-text text-danger">
                  <del>{{ temp.origin_price }}</del>
                </p>
                元 / {{ temp.unit }}
              </div>
            </div>
          </div>
          <template v-for="img in temp.imagesUrl" :key="img">
            <img :src="img" alt="" class="images img-thumbnail m-2" />
          </template>
        </template>
        <p v-else class="mb-0 fs-6">請選擇一個商品查看</p>
      </div>
    </div>
  </div>
</template>

<!-- 樣式 -->
