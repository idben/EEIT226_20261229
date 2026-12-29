<script setup>
import { computed, reactive, ref, watch } from 'vue';

const form = reactive({
    name: '',
    email: '',
    password: '',
    confirmPassword: '',
    gender: '',
    interests: [],
    agree: false
})

const errors = reactive({
    name: null,
    email: null,
    password: null,
    confirmPassword: null
})

const isSubmitting = ref(false)
const isSubmitted = ref(false)

const validateName = () => {
    if (!form.name) {
        errors.name = '請輸入姓名'
    } else if (form.name.length < 2) {
        errors.name = '姓名至少需要 2 個字'
    } else {
        errors.name = ''
    }
    setTimeout(() => {
        if (errors.name === '') errors.name = null
    }, 2000)
}

const validateEmail = () => {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
    if (!form.email) {
        errors.email = '請輸入電子郵件'
    } else if (!emailRegex.test(form.email)) {
        errors.email = '請輸入有效的電子郵件格式'
    } else {
        errors.email = ''
    }
    setTimeout(() => {
        if (errors.email === '') errors.email = null
    }, 2000)
}

const validatePassword = () => {
    if (!form.password) {
        errors.password = '請輸入密碼'
    } else if (form.password.length < 8) {
        errors.password = '密碼至少需要 8 個字元'
    } else {
        errors.password = ''
    }

    if (form.confirmPassword) validateConfirmPassword()
    setTimeout(() => {
        if (errors.password === '') errors.password = null
    }, 2000)
}

const validateConfirmPassword = () => {
    if (!form.confirmPassword) {
        errors.confirmPassword = '請再次輸入密碼'
    } else if (form.confirmPassword !== form.password) {
        errors.confirmPassword = '兩次密碼輸入不一致'
    } else {
        errors.confirmPassword = ''
    }
    setTimeout(() => {
        if (errors.confirmPassword === '') errors.confirmPassword = null
    }, 2000)
}


const passwordStrength = computed(() => {
    const pwd = form.password
    if (!pwd) return 0

    let score = 0
    if (pwd.length >= 8) score++
    if (pwd.length >= 12) score++
    if (/[A-Z]/.test(pwd)) score++
    if (/[a-z]/.test(pwd)) score++
    if (/[0-9]/.test(pwd)) score++
    if (/[^A-Za-z0-9]/.test(pwd)) score++

    return score
})

const strengthLevel = computed(() => {
    if (passwordStrength.value <= 2) return { text: '弱', color: '#e74c3c', width: '33%' }
    if (passwordStrength.value <= 4) return { text: '中等', color: '#f39c12', width: '66%' }
    return { text: '強', color: '#00b894', width: '100%' }
})

const isFormValid = computed(() => {
    // 是不是欄位都有填，是不是都沒有錯誤，是不是有按同意條款
    return form.name &&
        form.email &&
        form.password &&
        form.confirmPassword &&
        !form.agree &&
        !errors.name &&
        !errors.email &&
        !errors.password &&
        !errors.confirmPassword
})

const isFormValid2 = computed(() => {
    return form.name &&
        form.email &&
        form.password &&
        form.confirmPassword &&
        form.agree &&
        !errors.name &&
        !errors.email &&
        !errors.password &&
        !errors.confirmPassword
})


const handleSubmit = async () => {
    if (isSubmitted.value) return alert('已送出過表單')

    // 送出之前
    // validateName()
    // validateEmail()
    // validatePassword()
    // validateConfirmPassword()

    if(!isFormValid2) return

    isSubmitting.value = true
    // 開關行為，要在開關中寫處理
    // ajax: fetch() or Axios()
    // 非同步的行為
    // await 加 Promise可以把非同步的行為包裝成同步的執行結果
    // 使用Promise包計時器，模擬AJAX取API的非同步行為
    await new Promise((resolve, reject) => {
        setTimeout(() => {
            resolve()
        }, 1500)
    })
    isSubmitting.value = false
    isSubmitted.value = true
    // 在這區中，就是欄證驗證通過，表單已經送出
}

const handleReset = () => {
    Object.assign(form, {
        name: '',
        email: '',
        password: '',
        confirmPassword: '',
        gender: '',
        interests: [],
        agree: false
    })
    Object.assign(errors, {
        name: null,
        email: null,
        password: null,
        confirmPassword: null
    })
}


</script>
<template>
    <div class="container py-3">
        <h1>表單驗證</h1>
        <div :class="{ error: errors.name, success: form.name && errors.name === '' }" class="input-group mb-1">
            <span class="input-group-text">姓名</span>
            <input @input="validateName" v-model="form.name" type="text" class="form-control" autofocus>
        </div>
        <p v-if="errors.name" class="errors text-danger"><small>{{ errors.name }}</small></p>

        <div :class="{ error: errors.email, success: form.email && errors.email === '' }" class="input-group mb-1">
            <span class="input-group-text">信箱</span>
            <input @blur="validateEmail" v-model="form.email" type="text" class="form-control">
        </div>
        <p v-if="errors.email" class="errors text-danger"><small>{{ errors.email }}</small></p>

        <div :class="{ error: errors.password, success: form.password && errors.password === '' }"
            class="input-group mb-1">
            <span class="input-group-text">密碼</span>
            <input @input="validatePassword" v-model="form.password" type="password" class="form-control">
        </div>
        <p v-if="errors.password" class="errors text-danger"><small>{{ errors.password }}</small></p>
        <div v-if="form.password">
            <div class="strength-bar">
                <div :style="{
                    width: strengthLevel.width,
                    backgroundColor: strengthLevel.color
                }" class="strength-fill"></div>
            </div>
            <small :style="{ color: strengthLevel.color }">密碼強度：{{ strengthLevel.text }}</small>
        </div>


        <div :class="{ error: errors.confirmPassword, success: form.confirmPassword && errors.confirmPassword === '' }"
            class="input-group mb-1">
            <span class="input-group-text">確認密碼</span>
            <input @blur="validateConfirmPassword" v-model="form.confirmPassword" type="password" class="form-control">
        </div>
        <p v-if="errors.confirmPassword" class="errors text-danger"><small>{{ errors.confirmPassword }}</small></p>

        <div class="input-group mb-1">
            <span class="input-group-text">性別</span>
            <div class="input-group-text bg-white flex-fill">
                <label class="me-2 user-select-none">
                    <input v-model="form.gender" value="male" type="radio" class="form-check-input">
                    男
                </label>
                <label class="me-2 user-select-none">
                    <input v-model="form.gender" value="female" type="radio" class="form-check-input">
                    女
                </label>
            </div>
        </div>

        <div class="input-group mb-1">
            <span class="input-group-text">興趣</span>
            <div class="input-group-text bg-white flex-fill">
                <label class="me-2 user-select-none">
                    <input v-model="form.interests" value="科技" type="checkbox" class="form-check-input">
                    科技
                </label>
                <label class="me-2 user-select-none">
                    <input v-model="form.interests" value="運動" type="checkbox" class="form-check-input">
                    運動
                </label>
                <label class="me-2 user-select-none">
                    <input v-model="form.interests" value="音樂" type="checkbox" class="form-check-input">
                    音樂
                </label>
            </div>
        </div>

        <div class="input-group mb-1">
            <div class="input-group-text bg-white">
                <input v-model="form.agree" type="checkbox" class="form-check-input mt-0">
            </div>
            <span class="input-group-text flex-fill">我同意以上條款</span>
            <button @click="handleSubmit" class="btn btn-primary" :disabled="isFormValid">
                {{ isSubmitting ? '處理中...' : '送出' }}
            </button>
            <button @click="handleReset" class="btn btn-warning">重置表單</button>
        </div>

        <div class="progress" style="height: 1px" role="progressbar" aria-label="Basic example" aria-valuenow="50"
            aria-valuemin="0" aria-valuemax="100">
            <div class="progress-bar bg-warning" style="width: 55%"></div>
        </div>

        <pre>{{ form }}</pre>
        <pre>{{ errors }}</pre>

    </div>
</template>
<style scoped>
.input-group {

    /* .input-group 下的子元素 .error */
    /* .error{} */
    &.error {
        /* 等同 .input-group.error{} */
        border: 2px solid #eb0f0f;
        border-radius: 8px;
    }

    &.success {
        border: 2px solid #05eb10;
        border-radius: 8px;
    }
}

/* .input-group.error{} */
.strength-bar {
    height: 4px;
    background-color: #e9e9e9;
    border-radius: 10px;
    overflow: hidden;

    .strength-fill {
        background-color: #ed1818;
        height: 100%;
        width: 33%;
        transition: all 1s;
    }
}
</style>