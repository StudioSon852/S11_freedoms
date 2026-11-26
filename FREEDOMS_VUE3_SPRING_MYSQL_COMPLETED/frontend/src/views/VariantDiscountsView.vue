<script setup>
import { computed, onMounted, ref } from "vue";
import { api, errorMessage } from "../api";

const discounts = ref([]);
const products = ref([]);
const q = ref("");
const error = ref("");
const success = ref("");
const saving = ref(false);
const editingId = ref(null);

// Giá trị đại diện cho biến thể không có size hoặc màu.
const NO_SIZE = "__NO_SIZE__";
const NO_COLOR = "__NO_COLOR__";

const emptyForm = () => ({
  productId: "",
  sizeId: "",
  colorId: "",
  variantId: "",
  salesChannel: "BOTH",
  discountType: "PERCENT",
  discountValue: 10,
  startsAt: "",
  endsAt: "",
  reason: "",
});

const form = ref(emptyForm());

// Chỉ cho phép chọn sản phẩm đang kinh doanh.
// Khi sửa ưu đãi cũ vẫn giữ được sản phẩm đã ngừng kinh doanh.
const selectableProducts = computed(() =>
  products.value.filter(
    (p) => p.active || String(p.id) === String(form.value.productId),
  ),
);

// Sản phẩm Admin đang chọn.
const selectedProduct = computed(
  () =>
    products.value.find((p) => String(p.id) === String(form.value.productId)) ||
    null,
);

// Những biến thể thuộc sản phẩm đang chọn.
const availableVariants = computed(() => {
  if (!selectedProduct.value) return [];

  return (selectedProduct.value.variants || []).filter(
    (v) => v.active || String(v.id) === String(form.value.variantId),
  );
});

// Danh sách size của sản phẩm.
const sizeOptions = computed(() => {
  const map = new Map();

  availableVariants.value.forEach((v) => {
    const value = v.sizeId == null ? NO_SIZE : String(v.sizeId);

    if (!map.has(value)) {
      map.set(value, {
        value,
        label: v.size || "Size chuẩn",
      });
    }
  });

  return [...map.values()];
});

// So sánh cả trường hợp size hoặc màu không có giá trị.
function matchesChoice(actual, selected, noneValue) {
  if (selected === noneValue) return actual == null;
  if (!selected) return false;

  return String(actual) === String(selected);
}

// Những SKU thuộc size đang chọn.
const variantsBySize = computed(() => {
  if (!form.value.sizeId) return [];

  return availableVariants.value.filter((v) =>
    matchesChoice(v.sizeId, form.value.sizeId, NO_SIZE),
  );
});

// Danh sách màu phù hợp với size.
const colorOptions = computed(() => {
  const map = new Map();

  variantsBySize.value.forEach((v) => {
    const value = v.colorId == null ? NO_COLOR : String(v.colorId);

    if (!map.has(value)) {
      map.set(value, {
        value,
        label: v.color || "Màu chuẩn",
      });
    }
  });

  return [...map.values()];
});

// SKU phù hợp với cả sản phẩm, size và màu.
const matchingVariants = computed(() => {
  if (!form.value.sizeId || !form.value.colorId) return [];

  return availableVariants.value.filter(
    (v) =>
      matchesChoice(v.sizeId, form.value.sizeId, NO_SIZE) &&
      matchesChoice(v.colorId, form.value.colorId, NO_COLOR),
  );
});
// SKU cuối cùng được chọn.
const selectedVariant = computed(
  () =>
    matchingVariants.value.find(
      (v) => String(v.id) === String(form.value.variantId),
    ) || null,
);

// Khi đổi sản phẩm phải chọn lại size và màu.
function onProductChange() {
  form.value.sizeId = "";
  form.value.colorId = "";
  form.value.variantId = "";
}

// Khi đổi size phải chọn lại màu và SKU.
function onSizeChange() {
  form.value.colorId = "";
  form.value.variantId = "";
}

// Sau khi chọn màu, nếu chỉ có một SKU phù hợp
// thì tự động xác định biến thể đó.
function onColorChange() {
  const matches = matchingVariants.value;

  form.value.variantId = matches.length === 1 ? String(matches[0].id) : "";
}

function dateInput(value) {
  return value ? String(value).slice(0, 16) : "";
}

// Dữ liệu gửi đến API vẫn dùng đúng variantId hiện tại.
function body() {
  return {
    variantId: Number(form.value.variantId),
    salesChannel: form.value.salesChannel,
    discountType: form.value.discountType,
    discountValue: Number(form.value.discountValue),
    startsAt: form.value.startsAt || null,
    endsAt: form.value.endsAt || null,
    reason: form.value.reason,
    active: true,
  };
}

async function load() {
  error.value = "";

  try {
    const [d, p] = await Promise.all([
      api.get("/api/admin/variant-discounts", {
        params: { q: q.value },
      }),
      api.get("/api/admin/products"),
    ]);

    discounts.value = d.data || [];
    products.value = p.data || [];
  } catch (e) {
    error.value = errorMessage(e);
  }
}

// Tìm sản phẩm và biến thể theo ID để sửa ưu đãi.
function findProductVariant(variantId) {
  for (const product of products.value) {
    const variant = (product.variants || []).find(
      (v) => String(v.id) === String(variantId),
    );

    if (variant) return { product, variant };
  }

  return null;
}

function edit(d) {
  const found = findProductVariant(d.variantId);

  if (!found) {
    error.value = "Không tìm thấy SKU của ưu đãi này trong danh sách sản phẩm.";
    return;
  }

  editingId.value = d.id;

  form.value = {
    productId: String(found.product.id),
    sizeId:
      found.variant.sizeId == null ? NO_SIZE : String(found.variant.sizeId),
    colorId:
      found.variant.colorId == null ? NO_COLOR : String(found.variant.colorId),
    variantId: String(found.variant.id),

    salesChannel: d.channel,
    discountType: d.type,
    discountValue: d.value,
    startsAt: dateInput(d.startsAt),
    endsAt: dateInput(d.endsAt),
    reason: d.reason || "",
  };

  document.querySelector(".variant-discount-editor")?.scrollIntoView({
    behavior: "smooth",
    block: "start",
  });
}

function reset() {
  editingId.value = null;
  form.value = emptyForm();
}

async function save() {
  if (
    !form.value.productId ||
    !form.value.sizeId ||
    !form.value.colorId ||
!form.value.variantId
  ) {
    error.value = "Vui lòng chọn đầy đủ sản phẩm, size, màu và SKU.";
    return;
  }

  saving.value = true;
  error.value = "";
  success.value = "";

  try {
    const payload = body();

    if (editingId.value) {
      await api.patch(
        `/api/admin/variant-discounts/${editingId.value}`,
        payload,
      );

      success.value = "Đã cập nhật giảm giá biến thể.";
    } else {
      await api.post("/api/admin/variant-discounts", payload);

      success.value = "Đã tạo ưu đãi cho SKU đã chọn.";
    }

    reset();
    await load();
  } catch (e) {
    error.value = errorMessage(e);
  } finally {
    saving.value = false;
  }
}

async function toggle(d) {
  try {
    await api.patch(`/api/admin/variant-discounts/${d.id}`, {
      variantId: d.variantId,
      salesChannel: d.channel,
      discountType: d.type,
      discountValue: Number(d.value),
      startsAt: d.startsAt || null,
      endsAt: d.endsAt || null,
      reason: d.reason,
      active: !d.active,
    });

    success.value = d.active
      ? "Đã chuyển ưu đãi sang Dừng."
      : "Đã chuyển ưu đãi sang Hoạt động.";

    await load();
  } catch (e) {
    error.value = errorMessage(e);
  }
}

async function remove(d) {
  if (!confirm(`Xóa vĩnh viễn ưu đãi biến thể cho SKU ${d.sku}?`)) {
    return;
  }

  try {
    await api.delete(`/api/admin/variant-discounts/${d.id}`);

    success.value = "Đã xóa ưu đãi biến thể.";

    await load();
  } catch (e) {
    error.value = errorMessage(e);
  }
}

// Tự tải dữ liệu khi mở trang.
onMounted(load);
</script>

<template>
  <div class="view-wrap">
    <div class="view-heading">
      <div>
        <span class="eyebrow">SALES / VARIANT DISCOUNTS</span>
        <h1>Giảm giá biến thể</h1>
        <p>
          Chọn sản phẩm đã có trong Quản lý sản phẩm, sau đó chọn size, màu và
          SKU để tạo ưu đãi riêng.
        </p>
      </div>

      <button class="btn btn-outline" @click="load">Làm mới</button>
    </div>

    <p v-if="error" class="notice notice-error">
      {{ error }}
    </p>

    <p v-if="success" class="notice notice-success">
      {{ success }}
    </p>

    <!-- FORM TẠO GIẢM GIÁ -->
    <section class="surface-card variant-discount-editor">
      <div class="section-toolbar">
        <div>
          <span class="eyebrow">
            {{ editingId ? "UPDATE DISCOUNT" : "CREATE DISCOUNT" }}
          </span>

          <h2>
            {{
              editingId
                ? `Chỉnh sửa ưu đãi #${editingId}`
                : "Tạo ưu đãi mặt hàng"
            }}
          </h2>
        </div>

        <button v-if="editingId" class="btn btn-outline btn-sm" @click="reset">
          Hủy sửa
        </button>
      </div>

      <form class="coupon-form-grid" @submit.prevent="save">
        <!-- CHỌN SẢN PHẨM -->
        <label class="wide-field">
Sản phẩm

          <select v-model="form.productId" required @change="onProductChange">
            <option value="" disabled>
              Chọn sản phẩm trong Quản lý sản phẩm
            </option>

            <option
              v-for="p in selectableProducts"
              :key="p.id"
              :value="String(p.id)"
            >
              {{ p.name }} · {{ p.sku || p.id }}
            </option>
          </select>
        </label>

        <!-- CHỌN SIZE -->
        <label>
          Kích cỡ (Size)

          <select
            v-model="form.sizeId"
            required
            :disabled="!selectedProduct || !sizeOptions.length"
            @change="onSizeChange"
          >
            <option value="" disabled>Chọn size</option>

            <option v-for="s in sizeOptions" :key="s.value" :value="s.value">
              {{ s.label }}
            </option>
          </select>
        </label>

        <!-- CHỌN MÀU -->
        <label>
          Màu sắc

          <select
            v-model="form.colorId"
            required
            :disabled="!form.sizeId || !colorOptions.length"
            @change="onColorChange"
          >
            <option value="" disabled>Chọn màu</option>

            <option v-for="c in colorOptions" :key="c.value" :value="c.value">
              {{ c.label }}
            </option>
          </select>
        </label>

        <!-- CHỌN SKU CHÍNH XÁC -->
        <label v-if="matchingVariants.length > 1" class="wide-field">
          SKU tương ứng

          <select v-model="form.variantId" required>
            <option value="" disabled>Chọn SKU cần áp dụng giảm giá</option>

            <option
              v-for="v in matchingVariants"
              :key="v.id"
              :value="String(v.id)"
            >
              {{ v.sku }} · {{ Number(v.unitPrice).toLocaleString("vi-VN") }}₫
            </option>
          </select>
        </label>

        <!-- THÔNG TIN SKU ĐÃ XÁC ĐỊNH -->
        <div v-if="selectedVariant" class="wide-field">
          <div class="notice notice-success">
            <b>Biến thể được chọn:</b>
            {{ selectedVariant.sku }}
            <br />

            Size: {{ selectedVariant.size || "Size chuẩn" }}
            <br />

            Màu: {{ selectedVariant.color || "Màu chuẩn" }}
            <br />

            Giá bán:
            {{ Number(selectedVariant.unitPrice).toLocaleString("vi-VN") }}₫
            <br />

            Tồn kho: {{ selectedVariant.stockQuantity }}
          </div>
        </div>

        <div
          v-else-if="form.colorId && !matchingVariants.length"
          class="wide-field"
        >
          <p class="notice notice-error">
            Không tìm thấy SKU phù hợp với size và màu đã chọn.
          </p>
        </div>

        <!-- KÊNH -->
        <label>
          Kênh áp dụng
<select v-model="form.salesChannel">
            <option value="BOTH">Cả Online và Offline</option>
            <option value="ONLINE">Online</option>
            <option value="OFFLINE">Offline / POS</option>
          </select>
        </label>

        <!-- LOẠI GIẢM -->
        <label>
          Loại giảm

          <select v-model="form.discountType">
            <option value="PERCENT">Phần trăm (%)</option>
            <option value="AMOUNT">Số tiền / đôi (₫)</option>
          </select>
        </label>

        <label>
          Giá trị giảm

          <input v-model="form.discountValue" type="number" min="1" required />
        </label>

        <label>
          Bắt đầu

          <input v-model="form.startsAt" type="datetime-local" />
        </label>

        <label>
          Kết thúc

          <input v-model="form.endsAt" type="datetime-local" />
        </label>

        <label class="wide-field">
          Lý do

          <input v-model="form.reason" placeholder="Khuyến mãi cuối tuần..." />
        </label>

        <button
          class="btn btn-primary"
          type="submit"
          :disabled="saving || !form.variantId"
        >
          {{
            saving ? "Đang lưu..." : editingId ? "Lưu thay đổi" : "Tạo ưu đãi"
          }}
        </button>
      </form>
    </section>

    <!-- DANH SÁCH ƯU ĐÃI -->
    <section class="surface-card">
      <div class="section-toolbar">
        <div>
          <h2>Danh sách ưu đãi</h2>

          <small class="muted"> {{ discounts.length }} ưu đãi phù hợp </small>
        </div>

        <div class="search-tools">
          <input
            v-model="q"
            @keyup.enter="load"
            placeholder="Tìm tên sản phẩm / SKU..."
          />

          <button class="btn btn-outline btn-sm" @click="load">Tìm kiếm</button>
        </div>
      </div>

      <div v-for="d in discounts" :key="d.id" class="coupon-admin-card">
        <div>
          <b>{{ d.productName }}</b>

          <small>
            SKU {{ d.sku }} · {{ d.channel }} ·
            {{
              d.type === "PERCENT"
                ? `${d.value}%`
                : `${Number(d.value).toLocaleString("vi-VN")}₫`
            }}
          </small>

          <small>
            {{ d.reason || "Không có ghi chú" }} ·
            {{ d.startsAt || "Ngay lập tức" }}
            →
            {{ d.endsAt || "Không giới hạn" }}
          </small>
        </div>

        <div class="coupon-card-actions">
          <span :class="d.active ? 'text-success' : 'muted'">
            {{ d.active ? "Hoạt động" : "Dừng" }}
          </span>

          <button class="btn btn-outline btn-sm" @click="edit(d)">Sửa</button>

          <button class="btn btn-outline btn-sm" @click="toggle(d)">
            {{ d.active ? "Dừng" : "Hoạt động" }}
          </button>
<button class="btn btn-danger-outline btn-sm" @click="remove(d)">
            Xóa
          </button>
        </div>
      </div>

      <div v-if="!discounts.length" class="empty-state">
        Chưa có ưu đãi biến thể.
      </div>
    </section>
  </div>
</template>