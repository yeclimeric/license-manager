<template>
  <main class="login-page">
    <div class="language-switcher">
      <svg viewBox="0 0 24 24" fill="none" aria-hidden="true">
        <circle cx="12" cy="12" r="8.5" />
        <path d="M3.8 12h16.4M12 3.5c2.2 2.3 3.3 5.1 3.3 8.5S14.2 18.2 12 20.5M12 3.5C9.8 5.8 8.7 8.6 8.7 12s1.1 6.2 3.3 8.5" />
      </svg>
      <el-select v-model="currentLanguage" size="small" @change="handleLanguageChange">
        <el-option label="中文" value="zh" />
        <el-option label="English" value="en" />
        <el-option label="日本語" value="ja" />
      </el-select>
    </div>

    <section class="login-main">
      <div class="login-card">
        <div class="brand-mark">
          <img v-if="publicConfig.logoUrl" :src="publicConfig.logoUrl" :alt="siteName" class="brand-logo-img" />
          <svg v-else viewBox="0 0 41 40" fill="none" aria-hidden="true">
            <path d="M26.3125 11.4814L22.25 19.5947V22.7148L27.1191 13.0576L29.7393 18.1777L18.7988 40H0L13.5938 22.8037H14L13.8125 23.1201L7.46875 33.541H17.8438V16.9111L7.1875 25.6475L18.0312 10.1406L11.625 14.4463V14.2588L20.4375 0L26.3125 11.4814Z" fill="currentColor"/>
            <path d="M34.5498 39.9996H28.75L24.5938 32.8864L27.125 27.6246L34.5498 39.9996ZM41 39.9996H36.2705L27.9346 25.941L30.7188 20.1559L41 39.9996Z" fill="currentColor" opacity=".7"/>
          </svg>
        </div>
        <h1 class="site-name">{{ siteName }}</h1>
        <el-form ref="loginFormRef" :model="loginForm" :rules="loginRules" label-position="top" class="login-form" @submit.prevent="handleLogin">
          <el-form-item prop="username" :label="t('login.usernameLabel')">
            <el-input
              v-model="loginForm.username"
              :prefix-icon="User"
              size="large"
              clearable
              autocomplete="username"
            />
          </el-form-item>
          <el-form-item prop="password" :label="t('login.passwordLabel')">
            <el-input
              v-model="loginForm.password"
              type="password"
              :prefix-icon="Lock"
              size="large"
              show-password
              autocomplete="current-password"
              @keyup.enter="handleLogin"
            />
          </el-form-item>
          <div class="form-options">
            <el-checkbox v-model="rememberMe">{{ t('login.remember') }}</el-checkbox>
          </div>
          <el-button type="primary" native-type="submit" size="large" class="login-button" :loading="loading">
            {{ t('login.submit') }}
          </el-button>
        </el-form>
      </div>
    </section>

    <footer v-if="hasBeianInfo" class="beian-footer">
      <p class="copyright">© {{ currentYear }} {{ siteName }}</p>
      <p class="beian-line">
        <template v-if="icpNumber">
          <a v-if="icpHref" :href="icpHref" target="_blank" rel="noopener noreferrer">{{ icpNumber }}</a>
          <span v-else>{{ icpNumber }}</span>
        </template>
        <template v-if="icpNumber && publicSecurityNumber"><span class="beian-divider">|</span></template>
        <template v-if="publicSecurityNumber">
          <a v-if="publicSecurityHref" :href="publicSecurityHref" target="_blank" rel="noopener noreferrer">{{ publicSecurityNumber }}</a>
          <span v-else>{{ publicSecurityNumber }}</span>
        </template>
      </p>
    </footer>
  </main>
</template>

<script setup lang="ts">
import { computed, onMounted, reactive, ref } from 'vue'
import { useI18n } from 'vue-i18n'
import { useRouter } from 'vue-router'
import { ElMessage, type FormInstance, type FormRules } from 'element-plus'
import { Lock, User } from '@element-plus/icons-vue'
import { Login, type LoginRequest } from '@/api/user'
import { getPublicConfig } from '@/api/systemConfig'
import { useUserStore } from '@/store/modules/user'
import { changeLanguage, type SupportedLocale } from '@/utils/language'

const REMEMBER_KEY = 'loginInfo'
const DEFAULT_SITE_NAME = '软件授权管理系统'
const DEFAULT_ICP_URL = 'https://beian.miit.gov.cn/'
const DEFAULT_COMMUNITY_LOGIN = {
  username: 'admin',
  password: 'admin@123'
}
const { t, locale } = useI18n()

// 站点名、Logo 与备案信息来自公开配置：登录页在未认证时也要能读取。
// 取不到时退回内置品牌，不阻塞登录。
const publicConfig = reactive({
  siteName: DEFAULT_SITE_NAME,
  logoUrl: '',
  icpNumber: '',
  icpUrl: '',
  publicSecurityNumber: '',
  publicSecurityUrl: ''
})
const siteName = computed(() => publicConfig.siteName)

// 备案链接仅允许 http(s): 前缀，防止 javascript: 伪协议注入；不匹配则降级为纯文本
const isHttpUrl = (value: string): boolean => /^https?:\/\//i.test(value.trim())

const icpNumber = computed(() => publicConfig.icpNumber.trim())
const publicSecurityNumber = computed(() => publicConfig.publicSecurityNumber.trim())

// 两键均为空时整个备案区不渲染
const hasBeianInfo = computed(() => Boolean(icpNumber.value || publicSecurityNumber.value))

// ICP 链接留空时默认链接工信部备案系统
const icpHref = computed(() => {
  const url = publicConfig.icpUrl.trim()
  if (!url) return DEFAULT_ICP_URL
  return isHttpUrl(url) ? url : ''
})

// 公安备案留空或不安全时降级为纯文本
const publicSecurityHref = computed(() => {
  const url = publicConfig.publicSecurityUrl.trim()
  return isHttpUrl(url) ? url : ''
})

const currentYear = computed(() => new Date().getFullYear())

const loadPublicConfig = async () => {
  try {
    const res = await getPublicConfig()
    const configs = res.data || {}
    if (configs['system.site_name']) publicConfig.siteName = configs['system.site_name']
    if (configs['system.logo_url']) publicConfig.logoUrl = configs['system.logo_url']
    if (configs['system.icp_number']) publicConfig.icpNumber = configs['system.icp_number']
    if (configs['system.icp_url']) publicConfig.icpUrl = configs['system.icp_url']
    if (configs['system.public_security_number']) publicConfig.publicSecurityNumber = configs['system.public_security_number']
    if (configs['system.public_security_url']) publicConfig.publicSecurityUrl = configs['system.public_security_url']
    if (configs['system.favicon_url']) {
      const link = document.querySelector<HTMLLinkElement>('link[rel="icon"]')
      if (link) link.href = configs['system.favicon_url']
    }
    document.title = publicConfig.siteName
  } catch {
    // 公开配置不可用时保持内置品牌，备案区静默隐藏
  }
}
const router = useRouter()
const userStore = useUserStore()
const loginFormRef = ref<FormInstance>()
const loading = ref(false)
const rememberMe = ref(false)
const currentLanguage = ref(locale.value as SupportedLocale)
const loginForm = reactive({ ...DEFAULT_COMMUNITY_LOGIN })
const loginRules: FormRules = {
  username: [
    { required: true, message: () => t('login.error.usernameRequired'), trigger: 'blur' },
    { min: 3, message: () => t('login.error.usernameMinLength'), trigger: 'blur' }
  ],
  password: [
    { required: true, message: () => t('login.error.passwordRequired'), trigger: 'blur' },
    { min: 6, message: () => t('login.error.passwordMinLength'), trigger: 'blur' }
  ]
}

const handleLanguageChange = (lang: SupportedLocale) => {
  changeLanguage(lang)
  currentLanguage.value = lang
}

const loadRememberedUsername = () => {
  const saved = localStorage.getItem(REMEMBER_KEY)
  if (!saved) return
  try {
    const value = JSON.parse(saved) as { username?: string; password?: string }
    if (value.username) {
      loginForm.username = value.username
      loginForm.password = ''
      rememberMe.value = true
      localStorage.setItem(REMEMBER_KEY, JSON.stringify({ username: value.username }))
    } else {
      localStorage.removeItem(REMEMBER_KEY)
    }
  } catch {
    localStorage.removeItem(REMEMBER_KEY)
  }
}

const handleLogin = async () => {
  if (!loginFormRef.value || loading.value) return
  const valid = await loginFormRef.value.validate().catch(() => false)
  if (!valid) return
  loading.value = true
  try {
    const loginData: LoginRequest = { username: loginForm.username, password: loginForm.password }
    const response = await Login(loginData)
    if (response.code !== '000000' || !response.data?.token || !response.data?.user_info) {
      ElMessage.error(response.message || t('login.error.general'))
      return
    }
    userStore.setLoginData(response.data.token, {
      username: response.data.user_info.username,
      role: response.data.user_info.role
    })
    if (rememberMe.value) localStorage.setItem(REMEMBER_KEY, JSON.stringify({ username: loginForm.username }))
    else localStorage.removeItem(REMEMBER_KEY)
    ElMessage.success(response.message || t('login.success'))
    await router.push('/dashboard')
  } catch (error: any) {
    ElMessage.error(error?.backendMessage || error?.response?.data?.message || error?.message || t('login.error.general'))
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  loadPublicConfig()
  loadRememberedUsername()
})
</script>

<style lang="scss" scoped>
.login-page { min-height:100vh; display:flex; flex-direction:column; background:#f8fbfa; }
.language-switcher { position:absolute; top:24px; right:28px; z-index:2; width:132px; }
.language-switcher>svg { position:absolute; top:50%; left:12px; z-index:2; width:17px; height:17px; color:#647870; transform:translateY(-50%); pointer-events:none; }
.language-switcher>svg :is(circle,path) { stroke:currentColor; stroke-width:1.5; stroke-linecap:round; stroke-linejoin:round; }
.language-switcher :deep(.el-select__wrapper) { min-height:38px; padding-left:38px; border:1px solid #cddcd7; border-radius: $border-radius-base; background:#fff; box-shadow:none; transition:border-color .2s ease,background-color .2s ease; }
.language-switcher :deep(.el-select__wrapper:hover) { border-color:#82a69a; background:#f4faf7; }
.language-switcher :deep(.el-select__wrapper.is-focused) { border-color:#019c7c; box-shadow:0 0 0 1px #019c7c; }
.language-switcher:focus-within>svg { color:#019c7c; }
.login-main { flex:1; display:flex; align-items:center; justify-content:center; padding:96px 24px 48px; }
.login-card { width:min(100%,400px); padding:40px 36px 36px; background:#fff; border-radius:12px; box-shadow:0 8px 32px rgba(23,35,31,.06); }
.brand-mark { display:flex; align-items:center; justify-content:center; margin-bottom:20px; }
.brand-mark svg,.brand-logo-img { width:56px; height:56px; color:#019c7c; }
.site-name { margin:0 0 32px; color:#17231f; font-size:22px; font-weight:600; line-height:1.3; letter-spacing:-.01em; text-align:center; }
.login-form :deep(.el-form-item) { margin-bottom:20px; }
.login-form :deep(.el-form-item__label) { color:#52665f; font-size:14px; line-height:1.6; }
.login-form :deep(.el-form-item__label::before) { display:none; }
.login-form :deep(.el-input__wrapper) { border:1px solid #cddcd7; border-radius:8px; background:#fff; box-shadow:none; }
.login-form :deep(.el-input__wrapper:hover) { border-color:#8eaaa1; }
.login-form :deep(.el-input__wrapper.is-focus) { border-color:#019c7c; box-shadow:0 0 0 1px #019c7c; }
.login-form :deep(input:-webkit-autofill),
.login-form :deep(input:-webkit-autofill:hover),
.login-form :deep(input:-webkit-autofill:focus) { -webkit-text-fill-color:#17231f; -webkit-box-shadow:0 0 0 1000px #fff inset; caret-color:#17231f; }
.form-options { margin:0 0 24px; display:flex; justify-content:space-between; }
.login-form :deep(.el-input__wrapper) { height:48px; min-height:48px; }
.login-button { width:100%; height:48px; min-height:48px; border-radius:8px; font-size:16px; font-weight:500; }
.beian-footer { margin-top:auto; padding:16px 24px 28px; display:flex; flex-direction:column; align-items:center; gap:6px; color:#8a9c95; font-size:13px; line-height:1.6; text-align:center; }
.beian-footer .copyright { margin:0; }
.beian-line { margin:0; display:flex; flex-wrap:wrap; align-items:center; justify-content:center; gap:4px 10px; }
.beian-footer a { color:inherit; text-decoration:none; transition:color .2s ease; }
.beian-footer a:hover { color:#019c7c; }
.beian-divider { opacity:.45; }
@media (max-width:480px) {
  .login-main { padding:88px 18px 32px; }
  .language-switcher { right:18px; }
  .login-card { padding:32px 22px 28px; }
  .site-name { font-size:20px; }
}
</style>