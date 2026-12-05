<template>
  <div class="space-y-6">
    <!-- Header -->
    <div class="d-flex align-items-center justify-content-between flex-wrap gap-3">
      <div>
        <div class="d-flex align-items-center gap-2 mb-1">
          <span class="badge bg-indigo-100 text-indigo-700 font-bold px-2.5 py-1 rounded-full text-xs">
            ADMIN INVENTORY
          </span>
          <span class="text-xs text-slate-400">Giám Sát Kho Hàng Toàn Sàn</span>
        </div>
        <h1 class="font-extrabold text-slate-900 text-2xl mb-0">Quản Lý Tồn Kho Toàn Sàn</h1>
      </div>
      <div class="d-flex align-items-center gap-2">
        <BaseButton variant="outline-primary" size="sm" :loading="loadingProducts" @click="loadProducts">
          <i class="bi bi-arrow-clockwise me-1"></i> Làm mới dữ liệu
        </BaseButton>
      </div>
    </div>

    <!-- KPI Summary Cards -->
    <div class="row g-3">
      <div class="col-6 col-lg-3">
        <div class="p-3 bg-white rounded-2xl border border-slate-200 shadow-sm">
          <span class="text-2xs font-bold text-slate-400 uppercase d-block">Tổng mã biến thể (SKU)</span>
          <strong class="text-2xl font-black text-slate-800 font-mono">{{ stats.total }}</strong>
        </div>
      </div>
      <div class="col-6 col-lg-3">
        <div class="p-3 bg-emerald-50/70 rounded-2xl border border-emerald-200 shadow-sm">
          <span class="text-2xs font-bold text-emerald-700 uppercase d-block">Còn hàng (&gt; 5 sp)</span>
          <strong class="text-2xl font-black text-emerald-700 font-mono">{{ stats.inStock }}</strong>
        </div>
      </div>
      <div class="col-6 col-lg-3">
        <div class="p-3 bg-amber-50/70 rounded-2xl border border-amber-200 shadow-sm">
          <span class="text-2xs font-bold text-amber-700 uppercase d-block">Sắp hết hàng (1–5 sp)</span>
          <strong class="text-2xl font-black text-amber-600 font-mono">{{ stats.lowStock }}</strong>
        </div>
      </div>
      <div class="col-6 col-lg-3">
        <div class="p-3 bg-rose-50/70 rounded-2xl border border-rose-200 shadow-sm">
          <span class="text-2xs font-bold text-rose-700 uppercase d-block">Hết hàng (0 sp)</span>
          <strong class="text-2xl font-black text-rose-600 font-mono">{{ stats.outOfStock }}</strong>
        </div>
      </div>
    </div>

    <!-- Filter & Table -->
    <BaseCard title="Danh Sách Tồn Kho Sản Phẩm Trên Sàn">
      <div class="d-flex flex-column flex-md-row align-items-md-center justify-content-between gap-3 mb-4">
        <div class="d-flex align-items-center gap-2 flex-wrap">
          <BaseButton
            v-for="tab in filterTabs"
            :key="tab.value"
            size="sm"
            :variant="statusFilter === tab.value ? 'primary' : 'outline-secondary'"
            @click="statusFilter = tab.value"
          >
            {{ tab.label }}
          </BaseButton>
        </div>
        <div class="w-full md:w-72">
          <input
            v-model="keyword"
            type="text"
            class="form-control form-control-sm"
            placeholder="Tìm theo tên sản phẩm, SKU, gian hàng..."
          />
        </div>
      </div>

      <BaseTable
        :loading="loadingProducts"
        :empty="filteredProducts.length === 0"
        empty-message="Không có dữ liệu tồn kho phù hợp"
      >
        <template #header>
          <th>Sản phẩm & Biến thể</th>
          <th>SKU</th>
          <th>Gian hàng</th>
          <th>Đơn giá</th>
          <th class="text-center">Tồn thực tế</th>
          <th class="text-center">Đang giữ chỗ</th>
          <th class="text-center">Khả dụng bán</th>
          <th>Trạng thái</th>
          <th class="text-end">Thao tác</th>
        </template>
        <template #body>
          <tr v-for="item in filteredProducts" :key="item.variantId">
            <td>
              <div class="d-flex align-items-center gap-2.5">
                <img
                  v-if="item.imageUrl"
                  :src="item.imageUrl"
                  alt=""
                  class="rounded-lg border border-slate-200 flex-shrink-0"
                  style="width: 42px; height: 42px; object-fit: cover;"
                  @error="onImgError"
                />
                <div
                  v-else
                  class="bg-slate-100 rounded-lg d-flex align-items-center justify-content-center text-slate-400 flex-shrink-0"
                  style="width: 42px; height: 42px;"
                >
                  <i class="bi bi-image"></i>
                </div>
                <div>
                  <div class="font-bold text-slate-800 text-sm">{{ item.productName }}</div>
                  <div class="text-xs text-slate-500">
                    {{ item.variantName || 'Mặc định' }} · #{{ item.variantId }}
                  </div>
                </div>
              </div>
            </td>
            <td>
              <span class="badge bg-slate-100 text-slate-700 font-mono">{{ item.sku || '—' }}</span>
            </td>
            <td class="text-sm text-slate-600">{{ item.shopName || '—' }}</td>
            <td class="font-mono text-sm font-semibold text-indigo-600">{{ formatVnd(item.price) }}</td>
            <td class="text-center font-mono font-bold text-slate-800">{{ item.stockQuantity }}</td>
            <td class="text-center font-mono font-semibold text-amber-600">{{ item.reservedQuantity }}</td>
            <td class="text-center font-mono font-extrabold text-indigo-700">{{ item.availableStock }}</td>
            <td>
              <BaseBadge :variant="stockBadge(item).variant">{{ stockBadge(item).label }}</BaseBadge>
            </td>
            <td class="text-end">
              <BaseButton
                size="sm"
                variant="outline-secondary"
                :loading="reconcilingId === item.variantId"
                @click="reconcileVariant(item)"
              >
                <i class="bi bi-arrow-repeat me-1"></i> Đồng bộ giữ chỗ
              </BaseButton>
            </td>
          </tr>
        </template>
      </BaseTable>
    </BaseCard>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import apiClient from '@/composables/useApi'
import { useNotifyStore } from '@/stores/notify'
import BaseCard from '@/components/common/BaseCard.vue'
import BaseButton from '@/components/common/BaseButton.vue'
import BaseBadge from '@/components/common/BaseBadge.vue'
import BaseTable from '@/components/common/BaseTable.vue'

const notify = useNotifyStore()

const products = ref([])
const loadingProducts = ref(false)
const reconcilingId = ref(null)
const statusFilter = ref('ALL')
const keyword = ref('')

const filterTabs = [
  { value: 'ALL', label: 'Tất cả' },
  { value: 'IN_STOCK', label: 'Còn hàng' },
  { value: 'LOW_STOCK', label: 'Sắp hết hàng' },
  { value: 'OUT_OF_STOCK', label: 'Hết hàng' },
]

const stats = computed(() => {
  const list = products.value
  return {
    total: list.length,
    inStock: list.filter((p) => p.availableStock > 5).length,
    lowStock: list.filter((p) => p.availableStock > 0 && p.availableStock <= 5).length,
    outOfStock: list.filter((p) => p.availableStock <= 0).length,
  }
})

const filteredProducts = computed(() => {
  const q = keyword.value.trim().toLowerCase()
  return products.value.filter((item) => {
    if (statusFilter.value === 'IN_STOCK' && item.availableStock <= 5) return false
    if (statusFilter.value === 'LOW_STOCK' && (item.availableStock <= 0 || item.availableStock > 5)) return false
    if (statusFilter.value === 'OUT_OF_STOCK' && item.availableStock > 0) return false
    if (!q) return true
    return (
      (item.productName || '').toLowerCase().includes(q) ||
      (item.variantName || '').toLowerCase().includes(q) ||
      (item.sku || '').toLowerCase().includes(q) ||
      (item.shopName || '').toLowerCase().includes(q)
    )
  })
})

async function loadProducts() {
  loadingProducts.value = true
  try {
    const res = await apiClient.get('/inventory/real-products')
    const list = res.data || res || []
    products.value = Array.isArray(list) ? list : []
  } catch (err) {
    notify.push('Không thể tải dữ liệu tồn kho toàn sàn.', 'danger')
  } finally {
    loadingProducts.value = false
  }
}

async function reconcileVariant(item) {
  reconcilingId.value = item.variantId
  try {
    await apiClient.put(`/inventory/variants/${item.variantId}/reconcile`)
    notify.push(`Đã đồng bộ lại lượng giữ chỗ cho SKU "${item.sku || item.variantId}".`, 'success')
    await loadProducts()
  } catch (err) {
    notify.push('Đồng bộ giữ chỗ thất bại. Vui lòng thử lại.', 'danger')
  } finally {
    reconcilingId.value = null
  }
}

function stockBadge(item) {
  if (item.availableStock <= 0) {
    return { variant: 'danger', label: 'Hết hàng' }
  }
  if (item.availableStock <= 5) {
    return { variant: 'warning', label: 'Sắp hết hàng' }
  }
  return { variant: 'success', label: 'Còn hàng' }
}

function formatVnd(val) {
  if (val == null) return '0 ₫'
  return new Intl.NumberFormat('vi-VN').format(val) + ' ₫'
}

const placeholderSvg =
  'data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxMDAiIGhlaWdodD0iMTAwIiB2aWV3Qm94PSIwIDAgMTAwIDEwMCI+PHJlY3Qgd2lkdGg9IjEwMCIgaGVpZ2h0PSIxMDAiIGZpbGw9IiNmMWY1ZjkiLz48cGF0aCBkPSJNMjUgNzAgTDQ1IDQ1IEw2MCA2MCBMNzAgNTAgTDgwIDcwIFoiIGZpbGw9IiNjYmQ1ZTEiLz48Y2lyY2xlIGN4PSIzOCIgY3k9IjM1IiByPSI3IiBmaWxsPSIjOTRhM2I4Ii8+PC9zdmc+'

function onImgError(e) {
  if (!e || !e.target) return
  e.target.onerror = null
  e.target.src = placeholderSvg
}

onMounted(() => {
  loadProducts()
})
</script>
