
<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'
import { useRoute } from 'vue-router'
import { api, errorMessage } from '../api'

const route = useRoute()

const order = ref(null)
const bank = ref({
  bankCode: import.meta.env.VITE_MB_BANK_CODE || '970422',
  bankAccount: import.meta.env.VITE_MB_BANK_ACCOUNT || '',
  bankAccountName: import.meta.env.VITE_MB_BANK_ACCOUNT_NAME || '',
  bankName: 'MB Bank'
})

const loading = ref(true)
const busy = ref(false)
const error = ref('')
const message = ref('')
const qrUrl = ref('')
const checkingPayment = ref(false)

let paymentTimer = null

function buildVietQrUrl(amount, orderCode) {
  if (!bank.value.bankAccount) {
    throw new Error('Chưa cấu hình số tài khoản MB Bank.')
  }

  if (!bank.value.bankAccountName) {
    throw new Error('Chưa cấu hình tên chủ tài khoản MB Bank.')
  }

  const money = Math.round(Number(amount))

  if (!Number.isFinite(money) || money <= 0) {
    throw new Error('Số tiền thanh toán không hợp lệ.')
  }

  if (!orderCode) {
    throw new Error('Không tìm thấy mã đơn hàng.')
  }

  const params = new URLSearchParams({
    amount: String(money),
    addInfo: String(orderCode),
    accountName: bank.value.bankAccountName
  })

  return `https://img.vietqr.io/image/${bank.value.bankCode}-${bank.value.bankAccount}-compact2.png?${params.toString()}`
}

function stopPaymentChecker() {
  if (paymentTimer) {
    clearInterval(paymentTimer)
    paymentTimer = null
  }
}

async function checkPaymentStatus() {
  if (!order.value || checkingPayment.value) return

  if (order.value.paymentStatus === 'PAID') {
    stopPaymentChecker()
    return
  }

  checkingPayment.value = true

  try {
    const response = await api.get(
      `/payment/${order.value.id}/status`
    )

    const data = response.data

    if (
      data?.paid === true ||
      String(data?.paymentStatus || '').toUpperCase() === 'PAID'
    ) {
      order.value.paymentStatus = 'PAID'
      order.value.orderStatus = data.orderStatus

      message.value = 'Thanh toán thành công! Hệ thống đã xác nhận giao dịch.'

      stopPaymentChecker()
    }
  } catch (e) {
    console.warn('Không kiểm tra được trạng thái thanh toán:', e)
  } finally {
    checkingPayment.value = false
  }
}

function startPaymentChecker() {
  stopPaymentChecker()

  if (!order.value || order.value.paymentStatus === 'PAID') return

  paymentTimer = setInterval(checkPaymentStatus, 3000)
  checkPaymentStatus()
}

async function load() {
  loading.value = true
  error.value = ''
  qrUrl.value = ''

  try {
    const detail = await api.get(`/api/orders/${route.params.id}`)
    order.value = detail.data

    if (
      order.value.paymentMethod === 'BANK_TRANSFER' ||
      order.value.paymentMethod === 'TRANSFER' ||
      !order.value.paymentMethod
    ) {
      qrUrl.value = buildVietQrUrl(
        order.value.totalAmount,
        order.value.code
      )
    }

    if (order.value.paymentStatus !== 'PAID') {
      startPaymentChecker()
    } else {
      message.value = 'Thanh toán thành công!'
    }
  } catch (e) {
    error.value = errorMessage(e)
  } finally {
    loading.value = false
  }
}

async function submitted() {
  if (!order.value) return

  busy.value = true
  error.value = ''
  message.value = ''

  try {
    const response = await api.post(
      `/api/orders/${order.value.id}/transfer-submitted`
    )

    message.value =
      response.data?.message ||
      'Đã gửi thông báo chuyển khoản. Hệ thống đang chờ xác nhận.'

    await load()
  } catch (e) {
    error.value = errorMessage(e)
  } finally {
    busy.value = false
  }
}

onMounted(load)

onBeforeUnmount(() => {
  stopPaymentChecker()
})
</script>

<template>
  <div class="simple-page ocean-backdrop">
    <main class="narrow-main">

      <div class="page-heading">
        <span class="eyebrow">BANK TRANSFER</span>
        <h1>Thanh toán đơn hàng</h1>
      </div>

      <section v-if="loading" class="surface-card empty-state">
        Đang tải thông tin thanh toán…
      </section>

      <section
        v-else-if="order"
        class="surface-card payment-panel"
      >
        <div class="payment-head">
          <div>
            <small>Mã đơn hàng</small>
            <h2>{{ order.code }}</h2>
          </div>

          <span
            class="status-pill"
            :class="'status-' + String(order.paymentStatus).toLowerCase()"
          >
            {{ order.paymentStatus }}
          </span>
        </div>

        <div class="payment-total">
          <small>Số tiền cần chuyển</small>
          <strong>
            {{ Number(order.totalAmount).toLocaleString('vi-VN') }}đ
          </strong>
        </div>

        <div
          v-if="order.paymentStatus === 'PAID'"
          class="payment-success"
        >
          <div class="success-icon">✓</div>
          <h2>THANH TOÁN THÀNH CÔNG!</h2>
          <p>Hệ thống đã xác nhận thanh toán đơn hàng của bạn.</p>
        </div>

        <template v-else>
          <div v-if="qrUrl" class="qr-wrap">
            <img
              :src="qrUrl"
              alt="Mã QR chuyển khoản MB Bank"
            />

            <p>
              Quét mã QR bằng ứng dụng MB Bank.
              Kiểm tra đúng số tiền và nội dung chuyển khoản.
            </p>
          </div>

          <div v-else class="notice notice-warning">
            Chưa thể tạo mã QR. {{ error }}
          </div>

          <div class="bank-info">
            <p>
              <span>Ngân hàng</span>
              <b>MB Bank</b>
            </p>

            <p>
              <span>Số tài khoản</span>
              <b>{{ bank.bankAccount || 'Chưa cấu hình' }}</b>
            </p>

            <p>
              <span>Chủ tài khoản</span>
              <b>{{ bank.bankAccountName || 'Chưa cấu hình' }}</b>
            </p>

            <p>
              <span>Nội dung chuyển khoản</span>
              <b>{{ order.code }}</b>
            </p>
          </div>

          <p class="muted">
            Sau khi chuyển khoản, hệ thống sẽ tự kiểm tra trạng thái
            thanh toán. Vui lòng giữ trang này trong lúc chờ xác nhận.
          </p>

          <p v-if="order.paymentStatus === 'WAITING_CONFIRMATION'" class="notice notice-warning">
            Đã gửi thông báo chuyển khoản. Đang chờ xác nhận giao dịch.
          </p>

          <button
            class="btn btn-primary btn-block"
            :disabled="
              busy ||
              order.paymentStatus === 'WAITING_CONFIRMATION'
            "
            @click="submitted"
          >
            {{
              busy
                ? 'Đang gửi…'
                : order.paymentStatus === 'WAITING_CONFIRMATION'
                  ? 'Đang chờ xác nhận'
                  : 'Tôi đã chuyển khoản'
            }}
          </button>
        </template>

        <p v-if="message" class="notice notice-success">
          {{ message }}
        </p>

        <p v-if="error" class="notice notice-error">
          {{ error }}
        </p>

        <RouterLink to="/orders" class="back-link">
          Xem trạng thái đơn hàng
        </RouterLink>
      </section>

      <section v-else class="surface-card empty-state">
        Không tìm thấy thông tin đơn hàng.
      </section>

    </main>
  </div>
</template>

<style scoped>
.payment-success {
  text-align: center;
  padding: 28px 16px;
  margin: 20px 0;
  border-radius: 16px;
  background: #ecfdf3;
  color: #166534;
}

.success-icon {
  width: 64px;
  height: 64px;
  margin: 0 auto 14px;
  border-radius: 50%;
  background: #16a34a;
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 36px;
  font-weight: bold;
}

.payment-success h2 {
  font-size: 21px;
  margin: 10px 0;
}

.payment-success p {
  margin: 0;
}
</style>
