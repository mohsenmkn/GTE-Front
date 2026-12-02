<template>
  <main class="api-page" dir="rtl">
    <header class="page-header">
      <div class="header-main">
        <span class="header-icon" aria-hidden="true"><i class="pi pi-share-alt" /></span>
        <div>
          <p class="eyebrow">یکپارچه‌سازی سامانه‌ها</p>
          <h1>{{ title }}</h1>
          <p class="subtitle">صدور دسترسی محدود و ارائه امن اطلاعات پرسنلی و ساختار سازمانی</p>
        </div>
      </div>
      <span class="badge badge-blue">API v1</span>
    </header>

    <!-- ═══════ مدیریت دسترسی‌ها ═══════ -->
    <div v-if="section === 'clients'" class="clients-layout">
      <!-- فرم صدور توکن -->
      <section class="panel issue-panel" aria-labelledby="issue-title">
        <div class="panel-head">
          <h2 id="issue-title">صدور توکن جدید</h2>
          <p>برای هر سازمان یا سامانه یک توکن مستقل بسازید و فقط مجوزهای لازم را بدهید.</p>
        </div>

        <form class="issue-form" @submit.prevent="createClient">
          <label class="field">
            <span class="field-label">نام شخص یا سازمان <b class="req">*</b></span>
            <input v-model.trim="form.name" required maxlength="100" placeholder="مثلاً سامانه مالی" autocomplete="off" />
          </label>

          <div class="field">
            <span class="field-label">تاریخ انقضا <small>(اختیاری)</small></span>
            <JalaliDatePicker v-model="form.expires_at" placeholder="انتخاب تاریخ انقضا" />
            <small class="hint">در صورت خالی بودن، توکن تا زمان لغو معتبر می‌ماند.</small>
          </div>

          <fieldset class="field-block">
            <legend class="field-label">مجوزها <b class="req">*</b></legend>
            <label v-for="option in abilityOptions" :key="option.value" class="scope-card" :class="{ selected: form.abilities.includes(option.value) }">
              <input v-model="form.abilities" type="checkbox" :value="option.value" />
              <span class="scope-copy">
                <strong>{{ option.title }}</strong>
                <small>{{ option.description }}</small>
              </span>
            </label>
          </fieldset>

          <fieldset v-if="attendanceSelected" class="field-block" aria-describedby="unit-scope-help">
            <legend class="field-label">واحدهای مجاز کنترل تردد <b class="req">*</b></legend>
            <input v-model.trim="unitQuery" type="search" class="unit-search" placeholder="جستجوی واحد…" aria-label="جستجوی واحد" />
            <div class="unit-tools">
              <span :class="{ 'is-empty': !form.unit_ids.length }">{{ form.unit_ids.length }} واحد انتخاب شده</span>
              <span class="unit-tools-actions">
                <button type="button" class="link-button" :disabled="!hasExpandable" @click="expandAll">باز کردن همه</button>
                <button type="button" class="link-button" :disabled="!expandedIds.size" @click="collapseAll">بستن همه</button>
                <button type="button" class="link-button" :disabled="!form.unit_ids.length" @click="form.unit_ids = []">پاک‌کردن</button>
              </span>
            </div>

            <ul v-if="selectedUnitNodes.length" class="selected-chips" aria-label="واحدهای انتخاب‌شده">
              <li v-for="node in selectedUnitNodes" :key="node.id" class="selected-chip">
                <span>{{ node.title }}</span>
                <button type="button" :aria-label="`حذف ${node.title}`" @click="removeUnit(node.id)"><i class="pi pi-times" /></button>
              </li>
            </ul>

            <ul class="unit-tree">
              <li
                  v-for="row in unitRows"
                  :key="row.node.id"
                  class="tree-row"
                  :class="[`depth-${Math.min(row.depth, 4)}`, { covered: row.coveredBy, 'is-parent': row.hasChildren, 'is-checked': row.checked }]"
                  :style="{ paddingInlineStart: `${row.depth * 22 + 6}px` }"
              >
                <button
                    v-if="row.hasChildren"
                    type="button"
                    class="tree-toggle"
                    :aria-expanded="row.open"
                    :aria-label="`${row.open ? 'بستن' : 'باز کردن'} ${row.node.title}`"
                    @click="toggleNode(row.node.id)"
                >
                  <i :class="row.open ? 'pi pi-chevron-down' : 'pi pi-chevron-left'" />
                </button>
                <span v-else class="tree-spacer" aria-hidden="true" />

                <label class="tree-label">
                  <input
                      type="checkbox"
                      :checked="row.checked"
                      :indeterminate.prop="row.indeterminate"
                      :disabled="Boolean(row.coveredBy)"
                      @change="toggleUnit(row.node, $event.target.checked)"
                  />
                  <span class="tree-title">{{ row.node.title }}</span>
                  <small v-if="row.coveredBy" class="tree-note">شامل در «{{ row.coveredBy.title }}»</small>
                  <small v-else-if="row.hasChildren" class="tree-note">{{ row.node.descendantIds.length }} زیرمجموعه</small>
                </label>
              </li>
              <li v-if="!unitRows.length" class="unit-empty">واحدی پیدا نشد.</li>
            </ul>
            <small id="unit-scope-help" class="hint">با انتخاب هر واحد، پرسنل همان واحد و تمام زیرمجموعه‌های فعال آن در دسترس خواهند بود؛ پس برای زیرمجموعه‌ها نیازی به انتخاب جداگانه نیست.</small>
          </fieldset>

          <p v-if="error" class="error-message" role="alert"><i class="pi pi-exclamation-circle" />{{ error }}</p>

          <button class="button button-primary submit-button" type="submit" :disabled="!canSubmit">
            <i :class="saving ? 'pi pi-spin pi-spinner' : 'pi pi-key'" aria-hidden="true" />
            {{ saving ? 'در حال صدور…' : 'صدور توکن' }}
          </button>
        </form>
      </section>

      <!-- نتیجه و فهرست -->
      <div class="clients-side">
        <div v-if="newToken" class="token-alert" role="status">
          <div class="token-head">
            <strong><i class="pi pi-check-circle" /> توکن صادر شد</strong>
            <button type="button" class="icon-button" aria-label="بستن" @click="newToken = ''"><i class="pi pi-times" /></button>
          </div>
          <p>این مقدار فقط همین‌بار نمایش داده می‌شود؛ آن را همین حالا کپی و در جای امن نگه دارید.</p>
          <div class="token-box">
            <code dir="ltr">{{ newToken }}</code>
            <button class="button button-soft" type="button" @click="copy(newToken, 'token')">
              <i :class="copiedKey === 'token' ? 'pi pi-check' : 'pi pi-copy'" aria-hidden="true" />
              {{ copiedKey === 'token' ? 'کپی شد' : 'کپی توکن' }}
            </button>
          </div>
        </div>

        <section class="panel" aria-labelledby="list-title">
          <div class="panel-head row">
            <div>
              <h2 id="list-title">دسترسی‌های صادرشده</h2>
              <p v-if="!loading && clients.length">{{ clients.length }} دسترسی فعال ثبت شده است.</p>
            </div>
          </div>

          <div v-if="loading" class="skeleton-list" aria-busy="true" aria-label="در حال دریافت دسترسی‌ها">
            <span v-for="n in 3" :key="n" class="skeleton" />
          </div>

          <div v-else-if="!clients.length" class="empty-state">
            <i class="pi pi-key" aria-hidden="true" />
            <strong>هنوز توکنی صادر نشده است</strong>
            <p>برای شروع، از فرم کنار صفحه یک توکن بسازید.</p>
          </div>

          <div v-else class="table-wrap">
            <table>
              <thead>
              <tr><th>نام</th><th>مجوزها</th><th>آخرین استفاده</th><th>انقضا</th><th class="col-actions">عملیات</th></tr>
              </thead>
              <tbody>
              <tr v-for="client in clients" :key="client.id">
                <td class="cell-name">{{ displayName(client) }}</td>
                <td class="cell-scopes">
                  <span v-for="scope in visibleScopes(client)" :key="scope" class="badge badge-blue">{{ scopeLabel(scope) }}</span>
                  <template v-if="(client.unit_ids || []).length">
                    <span v-for="unitId in client.unit_ids.slice(0, 3)" :key="`unit-${unitId}`" class="badge badge-gray">{{ unitTitle(unitId) }}</span>
                    <span v-if="client.unit_ids.length > 3" class="badge badge-gray" :title="client.unit_ids.map(unitTitle).join('، ')">+{{ client.unit_ids.length - 3 }} واحد</span>
                  </template>
                </td>
                <td>{{ formatDate(client.last_used_at) }}</td>
                <td>
                  <span v-if="isExpired(client)" class="badge badge-red">منقضی شده</span>
                  <span v-else>{{ formatDate(client.expires_at) }}</span>
                </td>
                <td class="col-actions">
                    <span v-if="confirmingId === client.id" class="confirm-inline">
                      <span>لغو شود؟</span>
                      <button type="button" class="button button-danger" :disabled="revokingId === client.id" @click="revokeClient(client)">{{ revokingId === client.id ? '…' : 'بله' }}</button>
                      <button type="button" class="button button-ghost" @click="confirmingId = null">خیر</button>
                    </span>
                  <button v-else class="button button-danger-soft" type="button" @click="confirmingId = client.id">لغو دسترسی</button>
                </td>
              </tr>
              </tbody>
            </table>
          </div>
        </section>
      </div>
    </div>

    <!-- ═══════ مستندات API ═══════ -->
    <section v-else class="panel docs-panel">
      <div class="panel-head row">
        <div>
          <h2>{{ docs.heading }}</h2>
          <p>{{ docs.description }}</p>
        </div>
        <span class="badge badge-blue ability-badge" dir="ltr">{{ requiredAbility }}</span>
      </div>

      <div class="docs-body">
        <div class="doc-block">
          <h3>نشانی</h3>
          <div class="code-line">
            <span class="method">GET</span>
            <code dir="ltr">{{ endpoint }}</code>
            <button class="icon-button" type="button" :aria-label="copiedKey === 'endpoint' ? 'کپی شد' : 'کپی نشانی'" @click="copy(endpoint, 'endpoint')">
              <i :class="copiedKey === 'endpoint' ? 'pi pi-check' : 'pi pi-copy'" />
            </button>
          </div>
        </div>

        <div class="doc-block">
          <h3>احراز هویت</h3>
          <p>درخواست را با هدر زیر ارسال کنید؛ توکن را از بخش «مدیریت دسترسی‌ها» بگیرید.</p>
          <code class="inline-code" dir="ltr">Authorization: Bearer YOUR_TOKEN</code>
        </div>

        <div class="doc-block">
          <h3>پارامترها</h3>
          <div v-if="docs.params.length" class="table-wrap">
            <table class="params-table">
              <thead><tr><th>نام</th><th>وضعیت</th><th>توضیح</th></tr></thead>
              <tbody>
              <tr v-for="param in docs.params" :key="param.name">
                <td><code dir="ltr">{{ param.name }}</code></td>
                <td><span class="badge" :class="param.required ? 'badge-red' : 'badge-gray'">{{ param.required ? 'الزامی' : 'اختیاری' }}</span></td>
                <td>{{ param.description }}</td>
              </tr>
              </tbody>
            </table>
          </div>
          <p v-else class="muted">این API پارامتری ندارد.</p>
          <p v-if="docs.output" class="output-note"><strong>خروجی:</strong> {{ docs.output }}</p>
        </div>

        <div class="doc-block">
          <div class="block-title-row">
            <h3>نمونه درخواست</h3>
            <button class="button button-soft" type="button" @click="copy(curlExample, 'curl')">
              <i :class="copiedKey === 'curl' ? 'pi pi-check' : 'pi pi-copy'" aria-hidden="true" />
              {{ copiedKey === 'curl' ? 'کپی شد' : 'کپی دستور' }}
            </button>
          </div>
          <pre dir="ltr"><code>{{ curlExample }}</code></pre>
        </div>

        <p class="privacy-note"><i class="pi pi-shield" /> پاسخ شامل اطلاعات کاری و سازمانی لازم است و شماره تماس و کد ملی را برنمی‌گرداند.</p>
      </div>
    </section>
  </main>
</template>

<script setup>
import { computed, onBeforeUnmount, reactive, ref, watch } from 'vue'
import apiManagementService from '@/services/apiManagementService'
import JalaliDatePicker from '@/components/JalaliDatePicker.vue'

const props = defineProps({ section: { type: String, required: true } })
const section = computed(() => props.section)

/* ───────── عنوان‌ها و مستندات ───────── */
const title = computed(() => ({
  clients: 'مدیریت دسترسی‌ها',
  personnel: 'API پرسنل',
  hierarchy: 'API سلسله‌مراتب سازمانی',
  attendance: 'API کنترل تردد',
}[section.value]))

const apiBase = (import.meta.env.VITE_API_BASE_URL || `${window.location.origin}/api/v1`).replace(/\/$/, '')
const endpoint = computed(() => `${apiBase}/external/hr/${({ personnel: 'employees', hierarchy: 'org-chart', attendance: 'attendance' })[section.value]}`)
const requiredAbility = computed(() => ({ personnel: 'hr:employees:read', hierarchy: 'hr:hierarchy:read', attendance: 'hr:attendance:read' })[section.value])
const curlExample = computed(() => `curl -H "Accept: application/json" -H "Authorization: Bearer YOUR_TOKEN" "${endpoint.value}${section.value === 'personnel' ? '?per_page=25&unit_id=1' : section.value === 'attendance' ? '?date=1404/09/01&personnel_code=12345' : ''}"`)

const docsContent = {
  personnel: {
    heading: 'فهرست پرسنل',
    description: 'فهرست صفحه‌بندی‌شده با فیلترهای اختیاری.',
    params: [
      { name: 'search', required: false, description: 'جستجو در مشخصات پرسنل' },
      { name: 'unit_id', required: false, description: 'فیلتر بر اساس شناسه واحد' },
      { name: 'employee_type', required: false, description: 'فیلتر بر اساس نوع کارمند' },
      { name: 'is_active', required: false, description: 'فیلتر بر اساس وضعیت فعال بودن' },
      { name: 'per_page', required: false, description: 'تعداد نتیجه در هر صفحه، از ۱ تا ۱۰۰' },
    ],
    output: '',
  },
  hierarchy: {
    heading: 'سلسله‌مراتب سازمانی',
    description: 'دریافت درخت واحدها، سمت‌ها و کارکنان.',
    params: [],
    output: '',
  },
  attendance: {
    heading: 'کنترل تردد',
    description: 'دریافت سلسله‌مراتب و آخرین ساعت تردد پرسنل برای تاریخ انتخابی.',
    params: [
      { name: 'date', required: true, description: 'تاریخ شمسی با قالب YYYY/MM/DD' },
      { name: 'personnel_code', required: false, description: 'با ارسال آن فقط همان پرسنل برمی‌گردد؛ بدون آن، همه پرسنل دارای تردد آن روز برگردانده می‌شوند.' },
    ],
    output: 'تاریخ، کد پرسنلی، مسیر سلسله‌مراتب و آخرین ساعت تردد.',
  },
}
const docs = computed(() => docsContent[section.value] ?? { heading: '', description: '', params: [], output: '' })

/* ───────── مجوزها ───────── */
const abilityOptions = [
  { value: 'hr:employees:read', title: 'خواندن اطلاعات پرسنل', description: 'فهرست و مشخصات کاری پرسنل' },
  { value: 'hr:hierarchy:read', title: 'خواندن سلسله‌مراتب سازمانی', description: 'درخت واحدها، سمت‌ها و کارکنان' },
  { value: 'hr:attendance:read', title: 'خواندن اطلاعات کنترل تردد', description: 'آخرین ساعت تردد پرسنل واحدهای انتخابی' },
]
const scopeLabel = (scope) => scope === 'hr:employees:read' ? 'پرسنل' : scope === 'hr:hierarchy:read' ? 'سلسله‌مراتب' : scope === 'hr:attendance:read' ? 'کنترل تردد' : scope
const visibleScopes = (client) => client.abilities.filter((item) => !item.startsWith('hr:attendance:unit:') && !item.startsWith('hr:attendance:kasra-unit:'))

/* ───────── وضعیت ───────── */
const clients = ref([])
const units = ref([])
const loading = ref(false)
const saving = ref(false)
const error = ref('')
const newToken = ref('')
const confirmingId = ref(null)
const revokingId = ref(null)
const unitQuery = ref('')
const copiedKey = ref('')
const form = reactive({ name: '', abilities: [], unit_ids: [], expires_at: '' })

const attendanceSelected = computed(() => form.abilities.includes('hr:attendance:read'))
const canSubmit = computed(() =>
    !saving.value
    && form.name.trim().length > 0
    && form.abilities.length > 0
    && (!attendanceSelected.value || form.unit_ids.length > 0),
)

/* ───────── درخت واحدها ───────── */
// پیش‌فرض: همه گره‌ها بسته‌اند
const expandedIds = ref(new Set())

// اگر واحدها parent_id داشته باشند از آن استفاده می‌شود؛ وگرنه از ترتیب و level (فهرست پیش‌ترتیب)
const unitTree = computed(() => {
  const nodes = units.value.map((unit) => ({ ...unit, children: [], descendantIds: [] }))
  const byId = new Map(nodes.map((node) => [node.id, node]))
  const usesParentId = nodes.some((node) => node.parent_id != null)
  const roots = []
  const stack = []

  for (const node of nodes) {
    let parent = null
    if (usesParentId) {
      parent = node.parent_id != null ? byId.get(node.parent_id) ?? null : null
    } else {
      while (stack.length && stack[stack.length - 1].level >= node.level) stack.pop()
      parent = stack[stack.length - 1] ?? null
      stack.push(node)
    }
    if (parent) parent.children.push(node)
    else roots.push(node)
  }

  const fill = (node) => {
    node.descendantIds = node.children.flatMap((child) => [child.id, ...fill(child)])
    return node.descendantIds
  }
  roots.forEach(fill)
  return { roots, byId }
})

const hasExpandable = computed(() => [...unitTree.value.byId.values()].some((node) => node.children.length))
const selectedSet = computed(() => new Set(form.unit_ids))
const selectedUnitNodes = computed(() => form.unit_ids.map((id) => unitTree.value.byId.get(id)).filter(Boolean))

// واحدهایی که چون یکی از والدینشان انتخاب شده، خودکار پوشش داده می‌شوند
const coveredMap = computed(() => {
  const map = new Map()
  const walk = (node, cover) => {
    if (cover) map.set(node.id, cover)
    const next = cover ?? (selectedSet.value.has(node.id) ? node : null)
    node.children.forEach((child) => walk(child, next))
  }
  unitTree.value.roots.forEach((root) => walk(root, null))
  return map
})

// هنگام جستجو، مسیر نتایج خودکار باز می‌شود
const searchInfo = computed(() => {
  const query = unitQuery.value.trim()
  if (!query) return null
  const visible = new Set()
  const open = new Set()
  const walk = (node) => {
    const childHit = node.children.map(walk).some(Boolean)
    const selfHit = node.title.includes(query)
    if (selfHit || childHit) visible.add(node.id)
    if (childHit) open.add(node.id)
    return selfHit || childHit
  }
  unitTree.value.roots.forEach(walk)
  return { visible, open }
})

const unitRows = computed(() => {
  const rows = []
  const info = searchInfo.value
  const walk = (node, depth) => {
    if (info && !info.visible.has(node.id)) return
    const hasChildren = node.children.length > 0
    const open = hasChildren && (expandedIds.value.has(node.id) || Boolean(info?.open.has(node.id)))
    const coveredBy = coveredMap.value.get(node.id) ?? null
    const checked = selectedSet.value.has(node.id) || Boolean(coveredBy)
    const indeterminate = !checked && node.descendantIds.some((id) => selectedSet.value.has(id))
    rows.push({ node, depth, hasChildren, open, coveredBy, checked, indeterminate })
    if (open) node.children.forEach((child) => walk(child, depth + 1))
  }
  unitTree.value.roots.forEach((root) => walk(root, 0))
  return rows
})

const displayName = (client) => client.name.replace(/^api-management:/, '')
const unitTitle = (id) => units.value.find((unit) => unit.id === id)?.title || `واحد ${id}`
const formatDate = (value) => value ? new Date(value).toLocaleString('fa-IR') : '—'
const isExpired = (client) => Boolean(client.expires_at) && new Date(client.expires_at).getTime() < Date.now()

const toggleNode = (id) => {
  if (expandedIds.value.has(id)) expandedIds.value.delete(id)
  else expandedIds.value.add(id)
}
const expandAll = () => {
  expandedIds.value = new Set([...unitTree.value.byId.values()].filter((node) => node.children.length).map((node) => node.id))
}
const collapseAll = () => { expandedIds.value = new Set() }

// انتخاب والد، زیرمجموعه‌ها را پوشش می‌دهد؛ پس شناسه‌های زیرمجموعه از انتخاب حذف می‌شوند
const toggleUnit = (node, checked) => {
  if (checked) {
    const covered = new Set(node.descendantIds)
    form.unit_ids = [...form.unit_ids.filter((id) => !covered.has(id) && id !== node.id), node.id]
  } else {
    form.unit_ids = form.unit_ids.filter((id) => id !== node.id)
  }
}
const removeUnit = (id) => { form.unit_ids = form.unit_ids.filter((item) => item !== id) }

/* ───────── ارتباط با سرور ───────── */
async function loadClients() {
  if (section.value !== 'clients') return
  loading.value = true
  error.value = ''
  try {
    const [clientList, unitList] = await Promise.all([apiManagementService.listClients(), apiManagementService.listUnits()])
    clients.value = clientList
    units.value = unitList
  } catch {
    error.value = 'دریافت فهرست دسترسی‌ها ناموفق بود.'
  } finally {
    loading.value = false
  }
}

async function createClient() {
  if (!canSubmit.value) return
  saving.value = true
  error.value = ''
  newToken.value = ''
  try {
    const payload = { name: form.name, abilities: form.abilities }
    if (attendanceSelected.value) payload.unit_ids = form.unit_ids
    if (form.expires_at) {
      const expiryAtEndOfDay = new Date(`${form.expires_at}T23:59:59`)
      payload.expires_at = expiryAtEndOfDay.toISOString()
    }
    const result = await apiManagementService.createClient(payload)
    newToken.value = result.token
    form.name = ''
    form.abilities = []
    form.unit_ids = []
    form.expires_at = ''
    unitQuery.value = ''
    collapseAll()
    await loadClients()
  } catch {
    error.value = 'صدور توکن انجام نشد. مجوزها و اطلاعات واردشده را بررسی کنید.'
  } finally {
    saving.value = false
  }
}

async function revokeClient(client) {
  revokingId.value = client.id
  error.value = ''
  try {
    await apiManagementService.revokeClient(client.id)
    clients.value = clients.value.filter((item) => item.id !== client.id)
    confirmingId.value = null
  } catch {
    error.value = 'لغو دسترسی ناموفق بود.'
  } finally {
    revokingId.value = null
  }
}

/* ───────── کپی ───────── */
let copyTimer
async function copy(text, key) {
  try {
    await navigator.clipboard.writeText(text)
    copiedKey.value = key
    clearTimeout(copyTimer)
    copyTimer = setTimeout(() => { copiedKey.value = '' }, 2000)
  } catch {
    error.value = 'کپی خودکار انجام نشد؛ متن را دستی انتخاب و کپی کنید.'
  }
}
onBeforeUnmount(() => clearTimeout(copyTimer))

watch(section, loadClients, { immediate: true })
</script>

<style scoped>
.api-page {
  --ink: #172033;
  --muted: #64748b;
  --line: #e2e8f0;
  --line-strong: #cbd5e1;
  --bg-soft: #f8fafc;
  --brand: #2563eb;
  --brand-dark: #1d4ed8;
  --brand-soft: #eff6ff;
  --brand-ring: rgba(37, 99, 235, .18);
  --danger: #be123c;
  --danger-soft: #fff1f2;
  --ok: #166534;
  --ok-soft: #f0fdf4;
  --ok-line: #86efac;

  max-width: 1280px;
  margin: 0 auto;
  padding: 28px 24px 40px;
  color: var(--ink);
}

/* ═══════ هدر ═══════ */
.page-header { display: flex; align-items: center; justify-content: space-between; gap: 20px; margin-bottom: 22px; }
.header-main { display: flex; align-items: center; gap: 14px; }
.header-icon { display: grid; place-items: center; flex: 0 0 48px; width: 48px; height: 48px; border-radius: 14px; color: #fff; background: linear-gradient(135deg, var(--brand), var(--brand-dark)); font-size: 20px; }
.eyebrow { margin: 0 0 2px; color: var(--muted); font-size: 12.5px; }
.page-header h1 { margin: 0; font-size: 24px; font-weight: 800; }
.subtitle { margin: 4px 0 0; color: var(--muted); font-size: 13.5px; }

/* ═══════ پایه‌ها ═══════ */
.panel { border: 1px solid var(--line); border-radius: 16px; background: #fff; box-shadow: 0 4px 16px #0f172a08; }
.panel-head { padding: 20px 24px 0; }
.panel-head.row { display: flex; align-items: center; justify-content: space-between; gap: 16px; }
.panel-head h2 { margin: 0; font-size: 17px; font-weight: 800; }
.panel-head p { margin: 5px 0 0; color: var(--muted); font-size: 13px; line-height: 1.9; }

.badge { display: inline-flex; align-items: center; margin: 2px; padding: 4px 10px; border-radius: 999px; font-size: 12px; white-space: nowrap; }
.badge-blue { color: var(--brand-dark); background: var(--brand-soft); }
.badge-gray { color: #475569; background: #f1f5f9; }
.badge-red { color: var(--danger); background: var(--danger-soft); }

.button { display: inline-flex; align-items: center; justify-content: center; gap: 7px; border: 0; border-radius: 9px; padding: 9px 15px; font: inherit; font-size: 13px; cursor: pointer; transition: background-color .15s, opacity .15s; }
.button:disabled { opacity: .5; cursor: not-allowed; }
.button-primary { color: #fff; background: var(--brand); }
.button-primary:not(:disabled):hover { background: var(--brand-dark); }
.button-soft { color: var(--brand-dark); background: #dbeafe; }
.button-soft:hover { background: #bfdbfe; }
.button-danger-soft { padding: 7px 12px; color: var(--danger); background: var(--danger-soft); }
.button-danger-soft:hover { background: #ffe4e6; }
.button-danger { padding: 6px 12px; color: #fff; background: var(--danger); }
.button-ghost { padding: 6px 12px; color: var(--muted); background: transparent; }
.button-ghost:hover { background: #f1f5f9; }
.icon-button { display: grid; place-items: center; width: 32px; height: 32px; border: 0; border-radius: 8px; color: var(--muted); background: transparent; cursor: pointer; }
.icon-button:hover { color: var(--ink); background: rgba(15, 23, 42, .06); }
.link-button { border: 0; padding: 0; color: var(--brand-dark); background: none; font: inherit; font-size: 12.5px; cursor: pointer; }
.link-button:disabled { color: #94a3b8; cursor: default; }
.link-button:not(:disabled):hover { text-decoration: underline; }

.req { color: var(--danger); }
.hint { color: var(--muted); font-size: 12px; line-height: 1.8; font-weight: 400; }
.muted { color: var(--muted); font-size: 13px; }
.error-message { display: flex; align-items: center; gap: 8px; margin: 0; padding: 10px 12px; border-radius: 10px; color: #b91c1c; background: #fef2f2; font-size: 13px; }

/* ═══════ چیدمان مدیریت دسترسی‌ها ═══════ */
.clients-layout { display: grid; grid-template-columns: minmax(340px, 430px) minmax(0, 1fr); gap: 20px; align-items: start; }
.clients-side { display: grid; gap: 20px; min-width: 0; }

/* ═══════ فرم صدور ═══════ */
.issue-form { display: grid; gap: 18px; padding: 20px 24px 24px; }
.field, .field-block { display: flex; flex-direction: column; gap: 8px; min-width: 0; margin: 0; padding: 0; border: 0; }
.field-label { display: flex; align-items: center; gap: 4px; padding: 0; font-size: 13px; font-weight: 700; }
.field-label small { color: var(--muted); font-weight: 400; }
.issue-form input:not([type=checkbox]):not([type=search]),
.unit-search { min-height: 42px; padding: 8px 12px; border: 1px solid var(--line-strong); border-radius: 10px; color: var(--ink); background: #fff; font: inherit; font-size: 13.5px; }
.issue-form input:focus-visible, .unit-search:focus-visible { border-color: var(--brand); outline: 0; box-shadow: 0 0 0 3px var(--brand-ring); }

.scope-card { display: flex; align-items: flex-start; gap: 12px; padding: 12px 14px; border: 1px solid var(--line); border-radius: 12px; cursor: pointer; transition: border-color .15s, background-color .15s; }
.scope-card:hover { border-color: var(--line-strong); }
.scope-card.selected { border-color: var(--brand); background: var(--brand-soft); }
.scope-card input { width: 17px; height: 17px; margin-top: 3px; accent-color: var(--brand); }
.scope-copy { display: grid; gap: 2px; }
.scope-copy strong { font-size: 13.5px; }
.scope-copy small { color: var(--muted); font-size: 12px; }

.unit-tools { display: flex; align-items: center; justify-content: space-between; gap: 10px; font-size: 12.5px; color: var(--brand-dark); }
.unit-tools .is-empty { color: var(--muted); }
.unit-tools-actions { display: flex; gap: 14px; }
.selected-chips { display: flex; flex-wrap: wrap; gap: 6px; margin: 0; padding: 0; list-style: none; }
.selected-chip { display: inline-flex; align-items: center; gap: 4px; padding: 3px 4px 3px 10px; border-radius: 999px; color: var(--brand-dark); background: var(--brand-soft); font-size: 12px; }
.selected-chip button { display: grid; place-items: center; width: 20px; height: 20px; border: 0; border-radius: 50%; color: inherit; background: transparent; font-size: 10px; cursor: pointer; }
.selected-chip button:hover { background: rgba(37, 99, 235, .15); }

.unit-tree { max-height: 320px; margin: 0; padding: 4px; overflow-y: auto; border: 1px solid var(--line); border-radius: 10px; background: var(--bg-soft); list-style: none; }
/* هر سطح درخت یک رنگ دارد: مجموعه‌ها پررنگ‌تر و زیرمجموعه‌ها با رنگ سطح خودشان */
.tree-row { --tone: #2563eb; --tone-soft: #eff6ff; display: flex; align-items: center; gap: 4px; margin-bottom: 3px; border-inline-start: 4px solid var(--tone); border-radius: 8px; background: var(--tone-soft); transition: filter .15s; }
.tree-row:last-child { margin-bottom: 0; }
.tree-row:hover { filter: brightness(.97); }
.tree-row.depth-0 { --tone: #2563eb; --tone-soft: #eff6ff; }
.tree-row.depth-1 { --tone: #059669; --tone-soft: #ecfdf5; }
.tree-row.depth-2 { --tone: #d97706; --tone-soft: #fffbeb; }
.tree-row.depth-3 { --tone: #7c3aed; --tone-soft: #f5f3ff; }
.tree-row.depth-4 { --tone: #db2777; --tone-soft: #fdf2f8; }
.tree-row.is-parent .tree-title { color: var(--ink); font-weight: 700; }
.tree-row.is-checked { box-shadow: inset 0 0 0 1px var(--tone); }
.tree-row .tree-label input { accent-color: var(--tone); }
.tree-row .tree-toggle { color: var(--tone); }
.tree-row .tree-toggle:hover { color: var(--tone); background: rgba(15, 23, 42, .07); }
.tree-row .tree-note { color: var(--tone); opacity: .85; }
.tree-row.covered .tree-title { color: var(--muted); }
.tree-row.covered { opacity: .8; }
.tree-toggle, .tree-spacer { flex: 0 0 26px; width: 26px; height: 30px; }
.tree-toggle { display: grid; place-items: center; border: 0; border-radius: 6px; color: var(--muted); background: transparent; font-size: 11px; cursor: pointer; }
.tree-toggle:hover { color: var(--ink); background: #e2e8f0; }
.tree-label { display: flex; flex: 1; align-items: center; gap: 9px; min-width: 0; padding: 7px 0; font-size: 13px; cursor: pointer; }
.tree-label input { accent-color: var(--brand); }
.tree-title { overflow: hidden; text-overflow: ellipsis; }
.tree-note { margin-inline-start: auto; padding-inline-end: 8px; color: var(--muted); font-size: 11.5px; white-space: nowrap; }
.unit-empty { padding: 14px 10px; color: var(--muted); font-size: 13px; text-align: center; }

.submit-button { min-height: 44px; font-size: 14px; }

/* ═══════ توکن صادرشده ═══════ */
.token-alert { padding: 16px 18px; border: 1px solid var(--ok-line); border-radius: 14px; color: var(--ok); background: var(--ok-soft); }
.token-head { display: flex; align-items: center; justify-content: space-between; }
.token-head strong { display: flex; align-items: center; gap: 8px; font-size: 14.5px; }
.token-alert p { margin: 6px 0 12px; font-size: 13px; line-height: 1.9; }
.token-box { display: grid; grid-template-columns: minmax(0, 1fr) auto; align-items: center; gap: 10px; }
.token-box code { padding: 10px 12px; border-radius: 8px; color: #14532d; background: #fff; font-size: 12.5px; overflow-wrap: anywhere; user-select: all; }

/* ═══════ جدول ═══════ */
.panel .table-wrap, .skeleton-list, .empty-state { margin: 16px 24px 24px; }
.table-wrap { overflow-x: auto; border: 1px solid var(--line); border-radius: 12px; }
table { width: 100%; border-collapse: collapse; text-align: right; }
th, td { padding: 12px 14px; border-bottom: 1px solid var(--line); font-size: 13px; vertical-align: middle; }
th { color: #475569; background: var(--bg-soft); font-size: 12.5px; font-weight: 700; white-space: nowrap; }
tbody tr:last-child td { border-bottom: 0; }
tbody tr:hover { background: var(--bg-soft); }
.cell-name { font-weight: 700; white-space: nowrap; }
.cell-scopes { min-width: 220px; }
td:nth-child(3), td:nth-child(4) { white-space: nowrap; }
.col-actions { text-align: left; white-space: nowrap; }
.confirm-inline { display: inline-flex; align-items: center; gap: 6px; font-size: 12.5px; color: var(--danger); }

.skeleton-list { display: grid; gap: 10px; }
.skeleton { height: 46px; border-radius: 10px; background: linear-gradient(90deg, #f1f5f9, #e8edf3, #f1f5f9); background-size: 200% 100%; animation: shimmer 1.4s infinite linear; }
@keyframes shimmer { from { background-position: 200% 0; } to { background-position: -200% 0; } }

.empty-state { display: grid; justify-items: center; gap: 6px; padding: 36px 16px; border: 1px dashed var(--line-strong); border-radius: 12px; text-align: center; color: var(--muted); }
.empty-state i { display: grid; place-items: center; width: 46px; height: 46px; margin-bottom: 4px; border-radius: 50%; color: var(--brand); background: var(--brand-soft); font-size: 19px; }
.empty-state strong { color: var(--ink); font-size: 14.5px; }
.empty-state p { margin: 0; font-size: 13px; }

/* ═══════ مستندات ═══════ */
.docs-panel .panel-head { padding-bottom: 18px; border-bottom: 1px solid var(--line); }
.ability-badge { font-family: ui-monospace, monospace; }
.docs-body { display: grid; gap: 4px; padding: 8px 24px 24px; }
.doc-block { padding: 18px 0; border-bottom: 1px solid var(--line); }
.doc-block h3 { margin: 0 0 10px; font-size: 14.5px; font-weight: 800; }
.doc-block p { margin: 0 0 10px; color: #475569; font-size: 13.5px; line-height: 1.9; }
.block-title-row { display: flex; align-items: center; justify-content: space-between; margin-bottom: 10px; }
.block-title-row h3 { margin: 0; }

.code-line { display: flex; align-items: center; gap: 10px; padding: 8px 8px 8px 12px; border: 1px solid var(--line); border-radius: 10px; background: var(--bg-soft); }
.code-line code { flex: 1; min-width: 0; font-size: 13px; overflow-wrap: anywhere; }
.method { padding: 2px 8px; border-radius: 6px; color: var(--ok); background: #dcfce7; font-size: 11.5px; font-weight: 700; }
.inline-code, .params-table code { padding: 3px 8px; border-radius: 6px; color: var(--brand-dark); background: var(--brand-soft); font-size: 12.5px; }
.inline-code { display: inline-block; }
.output-note { margin: 12px 0 0 !important; }

pre { margin: 0; padding: 18px; overflow: auto; border-radius: 12px; color: #e2e8f0; background: #0f172a; font-size: 12.5px; line-height: 1.9; }
.privacy-note { display: flex; align-items: center; gap: 8px; margin: 14px 0 0; padding: 12px 14px; border-radius: 10px; color: #475569; background: var(--bg-soft); font-size: 13px; }
.privacy-note i { color: var(--brand); }

/* ═══════ دسترس‌پذیری و واکنش‌گرایی ═══════ */
.button:focus-visible, .icon-button:focus-visible, .link-button:focus-visible, .scope-card:focus-within { outline: 2px solid var(--brand); outline-offset: 2px; }
@media (prefers-reduced-motion: reduce) { .skeleton { animation: none; } .button, .scope-card { transition: none; } }

@media (max-width: 1000px) {
  .clients-layout { grid-template-columns: 1fr; }
}
@media (max-width: 700px) {
  .api-page { padding: 18px 12px 32px; }
  .page-header { align-items: flex-start; }
  .page-header h1 { font-size: 20px; }
  .panel-head, .issue-form { padding-inline: 16px; }
  .panel .table-wrap, .skeleton-list, .empty-state { margin-inline: 16px; }
  .docs-body { padding-inline: 16px; }
  .token-box { grid-template-columns: 1fr; }
  .panel-head.row { align-items: flex-start; flex-direction: column; }
}
</style>