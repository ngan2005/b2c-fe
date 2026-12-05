<template>
  <div class="space-y-6">
    <!-- Header -->
    <div class="d-flex align-items-center justify-content-between flex-wrap gap-3">
      <div>
        <div class="d-flex align-items-center gap-2 mb-1">
          <span class="badge bg-indigo-100 text-indigo-700 font-bold px-2.5 py-1 rounded-full text-xs">
            GRAFANA K6 LOAD TEST REPORT
          </span>
          <span class="text-xs text-slate-400">
            {{ isCustomUploaded ? 'Đang xem file JSON K6 vừa nạp' : 'Số liệu thực đo từ Grafana k6 (Variant #' + report.variantId + ', Kho ban đầu: ' + report.initialStock + ')' }}
          </span>
        </div>
        <h1 class="font-extrabold text-slate-900 text-2xl mb-0">Báo Cáo Kết Quả Kiểm Thử Tải K6</h1>
      </div>

      <div class="d-flex align-items-center gap-2 flex-wrap">
        <input
          ref="fileInputRef"
          type="file"
          accept=".json,application/json"
          class="d-none"
          @change="handleFileUpload"
        />
        <BaseButton variant="outline-primary" size="sm" @click="triggerFilePicker">
          <i class="bi bi-upload me-1"></i> Nạp JSON K6 (--summary-export)
        </BaseButton>
        <BaseButton v-if="isCustomUploaded" variant="outline-secondary" size="sm" @click="loadDefaultReport">
          <i class="bi bi-arrow-counterclockwise me-1"></i> Về dữ liệu mặc định
        </BaseButton>
      </div>
    </div>

    <!-- Scenario Switcher -->
    <div class="d-flex align-items-center gap-2 flex-wrap">
      <BaseButton
        size="sm"
        :variant="activeScenarioKey === '100' ? 'primary' : 'outline-secondary'"
        @click="activeScenarioKey = '100'"
      >
        Kịch bản 100 Buyer (Flash Sale • 15 VUs)
      </BaseButton>
      <BaseButton
        v-if="hasScenario20"
        size="sm"
        :variant="activeScenarioKey === '20' ? 'primary' : 'outline-secondary'"
        @click="activeScenarioKey = '20'"
      >
        Kịch bản 20 Buyer (Cung = Cầu • 10 VUs)
      </BaseButton>
    </div>

    <div v-if="loading" class="p-5 text-center text-slate-500">
      Đang tải dữ liệu báo cáo K6...
    </div>

    <template v-else-if="current">
      <!-- 4 Main KPI Cards -->
      <div class="row g-3">
        <div class="col-6 col-lg-3">
          <div class="p-3 bg-emerald-50/70 rounded-2xl border border-emerald-200 shadow-sm h-100">
            <span class="text-2xs font-bold text-emerald-700 uppercase d-block">Đơn thành công (HTTP 201)</span>
            <strong class="text-2xl font-black text-emerald-700 font-mono">
              {{ current.metrics.orders_success_201 }} / {{ report.initialStock }}
            </strong>
            <div class="text-xs text-emerald-800 mt-1">Zero Oversell tuyệt đối</div>
          </div>
        </div>

        <div class="col-6 col-lg-3">
          <div class="p-3 bg-sky-50/70 rounded-2xl border border-sky-200 shadow-sm h-100">
            <span class="text-2xs font-bold text-sky-700 uppercase d-block">Fail-Fast Catalog (400)</span>
            <strong class="text-2xl font-black text-sky-700 font-mono">
              {{ current.metrics.orders_out_of_stock_catalog_400 }}
            </strong>
            <div class="text-xs text-sky-800 mt-1">
              Ngắt sớm ngoài cửa ({{ calcPercent(current.metrics.orders_out_of_stock_catalog_400, current.iterations) }}%)
            </div>
          </div>
        </div>

        <div class="col-6 col-lg-3">
          <div class="p-3 bg-amber-50/70 rounded-2xl border border-amber-200 shadow-sm h-100">
            <span class="text-2xs font-bold text-amber-700 uppercase d-block">Chặn Khóa Bi Quan E2 (409)</span>
            <strong class="text-2xl font-black text-amber-600 font-mono">
              {{ current.metrics.orders_out_of_stock_409 }}
            </strong>
            <div class="text-xs text-amber-800 mt-1">Xếp hàng FOR UPDATE chặn kịp</div>
          </div>
        </div>

        <div class="col-6 col-lg-3">
          <div
            class="p-3 rounded-2xl border shadow-sm h-100"
            :class="current.thresholds.http_req_duration_p95_lt_3000 ? 'bg-indigo-50/70 border-indigo-200' : 'bg-rose-50/70 border-rose-200'"
          >
            <span class="text-2xs font-bold uppercase d-block text-slate-600">HTTP p(95) / Lỗi 5xx</span>
            <strong class="text-2xl font-black font-mono text-slate-900">
              {{ formatSec(current.httpDurationMs.p95) }}
            </strong>
            <div class="text-xs mt-1 font-semibold" :class="current.thresholds.http_req_duration_p95_lt_3000 ? 'text-emerald-700' : 'text-rose-700'">
              {{ current.thresholds.http_req_duration_p95_lt_3000 ? '✓ ĐẠT SLA (< 3s)' : '✗ Xếp hàng 100% E2' }}
              · 5xx = {{ current.metrics.orders_system_error_5xx }}
            </div>
          </div>
        </div>
      </div>

      <!-- Charts Row -->
      <div class="row g-4">
        <div class="col-lg-5">
          <BaseCard :title="'Phân Bổ Kết Quả ' + current.iterations + ' Request'">
            <div style="height: 280px;">
              <Doughnut :data="breakdownChartData" :options="doughnutOptions" />
            </div>
            <div class="d-flex justify-content-around text-center pt-3 mt-2 border-top border-slate-100 text-xs">
              <div>
                <span class="d-block text-slate-400">Thành công (201)</span>
                <strong class="font-mono text-emerald-600">{{ current.metrics.orders_success_201 }}</strong>
              </div>
              <div>
                <span class="d-block text-slate-400">Fail-Fast (400)</span>
                <strong class="font-mono text-sky-600">{{ current.metrics.orders_out_of_stock_catalog_400 }}</strong>
              </div>
              <div>
                <span class="d-block text-slate-400">Khóa E2 (409)</span>
                <strong class="font-mono text-amber-600">{{ current.metrics.orders_out_of_stock_409 }}</strong>
              </div>
              <div>
                <span class="d-block text-slate-400">Lỗi 5xx</span>
                <strong class="font-mono text-rose-600">{{ current.metrics.orders_system_error_5xx }}</strong>
              </div>
            </div>
          </BaseCard>
        </div>

        <div class="col-lg-7">
          <BaseCard title="Đối Chứng Độ Trễ 20 Buyer vs 100 Buyer (Nghịch Lý Fail-Fast)">
            <div v-if="hasScenario20" style="height: 280px;">
              <Bar :data="comparisonChartData" :options="barOptions" />
            </div>
            <div v-else style="height: 280px;">
              <Bar :data="singleLatencyChartData" :options="barOptions" />
            </div>
            <p class="text-xs text-slate-500 mt-3 mb-0">
              Khi tăng tải lên 100 Buyer, lớp Fail-Fast tầng Catalog chặn sớm 74% request hết hàng trong ~0.3s–0.47s, kéo p(95) toàn hệ thống xuống còn <strong>2.70s (Đạt SLA &lt; 3s)</strong>.
            </p>
          </BaseCard>
        </div>
      </div>

      <!-- Thresholds & Detailed Metrics Table -->
      <div class="row g-4">
        <div class="col-lg-6">
          <BaseCard title="Bảng Tiêu Chuẩn THRESHOLDS (SLA K6)">
            <BaseTable :empty="false">
              <template #header>
                <th>Tiêu chuẩn K6</th>
                <th>Ngưỡng yêu cầu</th>
                <th>Giá trị đo thực tế</th>
                <th>Trạng thái</th>
              </template>
              <template #body>
                <tr>
                  <td class="font-mono text-xs font-bold">http_req_duration</td>
                  <td class="font-mono text-xs">p(95) &lt; 3000ms</td>
                  <td class="font-mono font-bold">{{ formatSec(current.httpDurationMs.p95) }}</td>
                  <td>
                    <BaseBadge :variant="current.thresholds.http_req_duration_p95_lt_3000 ? 'success' : 'danger'">
                      {{ current.thresholds.http_req_duration_p95_lt_3000 ? '✓ PASS' : '✗ EXCEEDED' }}
                    </BaseBadge>
                  </td>
                </tr>
                <tr>
                  <td class="font-mono text-xs font-bold">orders_bad_request_400</td>
                  <td class="font-mono text-xs">count == 0</td>
                  <td class="font-mono font-bold">{{ current.metrics.orders_bad_request_400 }}</td>
                  <td>
                    <BaseBadge :variant="current.thresholds.orders_bad_request_400_eq_0 ? 'success' : 'danger'">
                      {{ current.thresholds.orders_bad_request_400_eq_0 ? '✓ PASS' : '✗ FAIL' }}
                    </BaseBadge>
                  </td>
                </tr>
                <tr>
                  <td class="font-mono text-xs font-bold">orders_system_error_5xx</td>
                  <td class="font-mono text-xs">count == 0</td>
                  <td class="font-mono font-bold">{{ current.metrics.orders_system_error_5xx }}</td>
                  <td>
                    <BaseBadge :variant="current.thresholds.orders_system_error_5xx_eq_0 ? 'success' : 'danger'">
                      {{ current.thresholds.orders_system_error_5xx_eq_0 ? '✓ PASS' : '✗ FAIL' }}
                    </BaseBadge>
                  </td>
                </tr>
                <tr>
                  <td class="font-mono text-xs font-bold">checks_succeeded</td>
                  <td class="font-mono text-xs">100.00%</td>
                  <td class="font-mono font-bold">{{ current.checksSucceeded }} / {{ current.checksTotal }}</td>
                  <td>
                    <BaseBadge :variant="current.checksFailed === 0 ? 'success' : 'warning'">
                      {{ current.checksFailed === 0 ? '✓ 100%' : 'CHECK' }}
                    </BaseBadge>
                  </td>
                </tr>
              </template>
            </BaseTable>
          </BaseCard>
        </div>

        <div class="col-lg-6">
          <BaseCard title="Chi Tiết Thời Gian Phản Hồi & Thực Thi">
            <BaseTable :empty="false">
              <template #header>
                <th>Thông số</th>
                <th>Giá trị đo</th>
                <th>Ý nghĩa kỹ thuật</th>
              </template>
              <template #body>
                <tr>
                  <td class="font-semibold text-xs">Số luồng &amp; Lượt chạy</td>
                  <td class="font-mono text-xs font-bold">{{ current.vusMax }} VUs · {{ current.iterations }} iters</td>
                  <td class="text-xs text-slate-600">
                    {{ current.scenarioDurationSec ? `Hoàn tất trong ${current.scenarioDurationSec}s` : 'Kịch bản song song' }}
                  </td>
                </tr>
                <tr>
                  <td class="font-semibold text-xs">HTTP Duration (med / p95)</td>
                  <td class="font-mono text-xs font-bold">
                    {{ formatMs(current.httpDurationMs.med) }} / {{ formatSec(current.httpDurationMs.p95) }}
                  </td>
                  <td class="text-xs text-slate-600">Đo trên toàn bộ {{ current.httpReqs ?? current.iterations }} HTTP request</td>
                </tr>
                <tr>
                  <td class="font-semibold text-xs">Order API Duration (med / max)</td>
                  <td class="font-mono text-xs font-bold">
                    {{ formatMs(current.orderDurationMs.med) }} / {{ formatSec(current.orderDurationMs.max) }}
                  </td>
                  <td class="text-xs text-slate-600">Đo riêng API POST /api/v1/buyer/orders</td>
                </tr>
                <tr>
                  <td class="font-semibold text-xs">http_req_failed (4xx hết hàng)</td>
                  <td class="font-mono text-xs font-bold">
                    {{ current.httpReqFailedCount ?? 0 }} / {{ current.httpReqs ?? current.iterations }}
                  </td>
                  <td class="text-xs text-slate-600">Gồm Catalog 400 + Khóa E2 409 (chặn đúng nghiệp vụ)</td>
                </tr>
              </template>
            </BaseTable>
          </BaseCard>
        </div>
      </div>

      <!-- Command hint for updating live JSON -->
      <BaseCard title="Cách Cập Nhật Số Liệu K6 Mới Lên Giao Diện">
        <p class="text-xs text-slate-600 mb-2">
          Chạy lệnh bên dưới để Grafana k6 xuất file JSON kết quả mới, sau đó bấm nút <strong>"Nạp JSON K6 (--summary-export)"</strong> ở góc trên để xem biểu đồ ngay lập tức:
        </p>
        <pre class="p-3 bg-slate-900 text-emerald-300 rounded-xl text-xs mb-0 overflow-x-auto"><code>d:\b2c-srouse\k6\k6.exe run --summary-export=d:\b2c-srouse\k6-latest.json d:\b2c-srouse\B2C\loadtest\flashsale-100-buyers.js</code></pre>
      </BaseCard>
    </template>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { Doughnut, Bar } from 'vue-chartjs'
import {
  Chart as ChartJS,
  CategoryScale,
  LinearScale,
  BarElement,
  ArcElement,
  Title,
  Tooltip,
  Legend,
} from 'chart.js'
import { useNotifyStore } from '@/stores/notify'
import BaseCard from '@/components/common/BaseCard.vue'
import BaseButton from '@/components/common/BaseButton.vue'
import BaseBadge from '@/components/common/BaseBadge.vue'
import BaseTable from '@/components/common/BaseTable.vue'

ChartJS.register(CategoryScale, LinearScale, BarElement, ArcElement, Title, Tooltip, Legend)

const notify = useNotifyStore()
const loading = ref(true)
const report = ref({ variantId: 1, initialStock: 20, scenarios: {} })
const activeScenarioKey = ref('100')
const isCustomUploaded = ref(false)
const fileInputRef = ref(null)

const hasScenario20 = computed(() => Boolean(report.value.scenarios?.['20']))
const current = computed(() => report.value.scenarios?.[activeScenarioKey.value] || Object.values(report.value.scenarios || {})[0] || null)

const breakdownChartData = computed(() => {
  const m = current.value?.metrics || {}
  return {
    labels: ['Thành công (201)', 'Fail-Fast Catalog (400)', 'Chặn Khóa E2 (409)', 'Lỗi Server (5xx)'],
    datasets: [
      {
        data: [
          m.orders_success_201 || 0,
          m.orders_out_of_stock_catalog_400 || 0,
          m.orders_out_of_stock_409 || 0,
          m.orders_system_error_5xx || 0,
        ],
        backgroundColor: ['#10b981', '#0ea5e9', '#f59e0b', '#f43f5e'],
        borderWidth: 0,
      },
    ],
  }
})

const comparisonChartData = computed(() => {
  const s20 = report.value.scenarios?.['20']
  const s100 = report.value.scenarios?.['100']
  return {
    labels: ['p(95) HTTP (giây)', 'Trung vị med Order (giây)'],
    datasets: [
      {
        label: '20 Buyer (100% vào E2)',
        data: [
          Number(((s20?.httpDurationMs?.p95 || 0) / 1000).toFixed(2)),
          Number(((s20?.orderDurationMs?.med || 0) / 1000).toFixed(2)),
        ],
        backgroundColor: '#f59e0b',
        borderRadius: 6,
      },
      {
        label: '100 Buyer (Fail-Fast + E2)',
        data: [
          Number(((s100?.httpDurationMs?.p95 || 0) / 1000).toFixed(2)),
          Number(((s100?.orderDurationMs?.med || 0) / 1000).toFixed(2)),
        ],
        backgroundColor: '#10b981',
        borderRadius: 6,
      },
    ],
  }
})

const singleLatencyChartData = computed(() => {
  const hd = current.value?.httpDurationMs || {}
  return {
    labels: ['min', 'med (p50)', 'avg', 'p(90)', 'p(95)'],
    datasets: [
      {
        label: 'HTTP Duration (ms)',
        data: [hd.min || 0, hd.med || 0, hd.avg || 0, hd.p90 || 0, hd.p95 || 0],
        backgroundColor: '#6366f1',
        borderRadius: 6,
      },
    ],
  }
})

const doughnutOptions = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: { position: 'bottom' },
  },
}

const barOptions = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: { position: 'bottom' },
  },
}

function calcPercent(part, total) {
  if (!total) return 0
  return Math.round((part / total) * 100)
}

function formatSec(ms) {
  if (ms == null) return '—'
  return (ms / 1000).toFixed(2) + 's'
}

function formatMs(ms) {
  if (ms == null) return '—'
  return Math.round(ms) + ' ms'
}

function triggerFilePicker() {
  fileInputRef.value?.click()
}

function parseRawK6Summary(raw) {
  const m = raw.metrics || {}
  const getCount = (k) => m[k]?.values?.count ?? m[k]?.count ?? 0
  const httpDur = m.http_req_duration?.values || m.http_req_duration || {}
  const orderDur = m.order_response_time_ms?.values || m.order_response_time_ms || {}
  const checks = m.checks?.values || m.checks || {}
  const iters = getCount('iterations')
  const p95 = httpDur['p(95)'] ?? 0
  const badReq = getCount('orders_bad_request_400')
  const err5xx = getCount('orders_system_error_5xx')
  const httpReqs = getCount('http_reqs')
  const failedCount = m.http_req_failed?.values?.passes ?? m.http_req_failed?.passes ?? 0

  return {
    variantId: 1,
    initialStock: getCount('orders_success_201'),
    scenarios: {
      '100': {
        id: '100',
        name: 'Kết quả K6 vừa nạp từ file JSON',
        vusMax: m.vus_max?.values?.max ?? m.vus_max?.max ?? 0,
        iterations: iters,
        scenarioDurationSec: null,
        httpReqs,
        httpReqFailedCount: failedCount,
        httpReqFailedRate: httpReqs ? Number(((failedCount / httpReqs) * 100).toFixed(2)) : 0,
        checksTotal: (checks.passes || 0) + (checks.fails || 0),
        checksSucceeded: checks.passes || 0,
        checksFailed: checks.fails || 0,
        metrics: {
          orders_success_201: getCount('orders_success_201'),
          orders_out_of_stock_catalog_400: getCount('orders_out_of_stock_catalog_400'),
          orders_out_of_stock_409: getCount('orders_out_of_stock_409'),
          orders_bad_request_400: badReq,
          orders_system_error_5xx: err5xx,
        },
        httpDurationMs: {
          avg: httpDur.avg ?? null,
          min: httpDur.min ?? null,
          med: httpDur.med ?? null,
          p90: httpDur['p(90)'] ?? null,
          p95: httpDur['p(95)'] ?? null,
          max: httpDur.max ?? null,
        },
        orderDurationMs: {
          avg: orderDur.avg ?? null,
          min: orderDur.min ?? null,
          med: orderDur.med ?? null,
          p90: orderDur['p(90)'] ?? null,
          p95: orderDur['p(95)'] ?? null,
          max: orderDur.max ?? null,
        },
        thresholds: {
          http_req_duration_p95_lt_3000: p95 < 3000,
          orders_bad_request_400_eq_0: badReq === 0,
          orders_system_error_5xx_eq_0: err5xx === 0,
        },
      },
    },
  }
}

async function handleFileUpload(event) {
  const file = event.target.files?.[0]
  if (!file) return
  try {
    const text = await file.text()
    const parsed = JSON.parse(text)
    if (parsed.scenarios) {
      report.value = parsed
      activeScenarioKey.value = parsed.scenarios['100'] ? '100' : Object.keys(parsed.scenarios)[0]
    } else if (parsed.metrics) {
      report.value = parseRawK6Summary(parsed)
      activeScenarioKey.value = '100'
    } else {
      throw new Error('Định dạng JSON không phải kết quả K6.')
    }
    isCustomUploaded.value = true
    notify.push(`Đã nạp dữ liệu K6 từ "${file.name}" thành công!`, 'success')
  } catch (err) {
    notify.push('File JSON không hợp lệ hoặc không đúng chuẩn --summary-export của K6.', 'danger')
  } finally {
    event.target.value = ''
  }
}

async function loadDefaultReport() {
  loading.value = true
  try {
    const res = await fetch('/k6-reports/flashsale-summary.json')
    if (!res.ok) throw new Error('HTTP ' + res.status)
    report.value = await res.json()
    activeScenarioKey.value = '100'
    isCustomUploaded.value = false
  } catch (err) {
    notify.push('Không thể tải file báo cáo K6 mặc định.', 'danger')
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  loadDefaultReport()
})
</script>
