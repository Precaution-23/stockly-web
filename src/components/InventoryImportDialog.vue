<script setup lang="ts">
import AppDialog from '@/components/dialogs/AppDialog.vue'
import { downloadFile, postFile } from '@/apollo-config/upload'
import { useSnackbarStore } from '@/store/snackbar'

// Bulk inventory import: pick the filled template → preview (nothing saved) → confirm (all or nothing)
const props = defineProps<{ modelValue: boolean }>()
const emit = defineEmits<{
  (e: 'update:modelValue', value: boolean): void
  (e: 'imported'): void
}>()

interface RowIssue { row: number; column: string; message: string }
interface Preview {
  rows: number
  units: number
  totalValue: number
  itemsToCreate: string[]
  itemsToApprove: string[]
  existingItems: number
  vendorsToCreate: string[]
  errors: RowIssue[]
  warnings: RowIssue[]
  preview: { row: number; name: string; quantity: number; unit_price: number; vendor: string | null; location: string | null; purchased_at: string; item: string }[]
}

const snackbar = useSnackbarStore()
const fileInput = ref<File[] | File | null>(null)
const preview = ref<Preview | null>(null)
const fileError = ref('')
const checking = ref(false)
const importing = ref(false)
const downloading = ref(false)

const file = computed(() => (Array.isArray(fileInput.value) ? fileInput.value[0] : fileInput.value) ?? null)
const hasErrors = computed(() => !!preview.value?.errors.length)
const canImport = computed(() => !!preview.value && !hasErrors.value && !!file.value)

const reset = () => {
  fileInput.value = null
  preview.value = null
  fileError.value = ''
}
watch(() => props.modelValue, (open) => { if (open) reset() })

// Validate as soon as a file is chosen
watch(file, async (f) => {
  preview.value = null
  fileError.value = ''
  if (!f) return
  checking.value = true
  try {
    preview.value = await postFile<Preview>('imports/inventory', f)
  }
  catch (e: any) {
    // Sheet-level problems (missing columns, unreadable file) come back as a message only
    if (e.data?.errors) preview.value = e.data
    else fileError.value = e.message
  }
  finally {
    checking.value = false
  }
})

const downloadTemplate = async () => {
  downloading.value = true
  try {
    await downloadFile('imports/inventory-template', 'stockly-inventory-template.xlsx')
  }
  catch (e: any) {
    snackbar.error(e)
  }
  finally {
    downloading.value = false
  }
}

const confirmImport = async () => {
  if (!file.value || !canImport.value) return
  importing.value = true
  try {
    const res = await postFile<{ message: string; firstNumber: string | null; lastNumber: string | null }>('imports/inventory?commit=1', file.value)
    snackbar.success(res.firstNumber ? `${res.message} (${res.firstNumber} … ${res.lastNumber})` : res.message)
    emit('imported')
    emit('update:modelValue', false)
  }
  catch (e: any) {
    if (e.data?.errors) preview.value = e.data
    snackbar.error(e)
  }
  finally {
    importing.value = false
  }
}

const money = (n: number) => Number(n).toLocaleString('en-GH', { minimumFractionDigits: 2, maximumFractionDigits: 2 })
const itemLabel = (s: string) => ({ new: 'New item', approve: 'Will approve', restore: 'Will restore', existing: 'Existing' }[s] ?? s)
const itemColor = (s: string) => ({ new: 'success', approve: 'warning', restore: 'warning', existing: 'default' }[s] ?? 'default')

const issueHeaders = [
  { title: 'Row', key: 'row', width: 70 },
  { title: 'Column', key: 'column', width: 140 },
  { title: 'Problem', key: 'message' },
]
const previewHeaders = [
  { title: 'Row', key: 'row', width: 60 },
  { title: 'Item', key: 'name' },
  { title: 'Qty', key: 'quantity' },
  { title: 'Unit Price', key: 'unit_price' },
  { title: 'Vendor', key: 'vendor' },
  { title: 'Location', key: 'location' },
  { title: 'Date', key: 'purchased_at' },
]
</script>

<template>
  <AppDialog
    :model-value="modelValue"
    title="Import Inventory from Excel"
    subtitle="Items go straight into inventory; nothing is saved until you confirm"
    :width="860"
    confirm-text="Import"
    :loading="importing"
    :can-submit="canImport"
    scrollable
    @update:model-value="(v: boolean) => emit('update:modelValue', v)"
    @confirm="confirmImport"
  >
    <template #default>
      <div class="d-flex align-center flex-wrap ga-3 mb-4">
        <div class="text-body-2 text-medium-emphasis flex-grow-1">
          Use the Stockly template: one row per item, with quantity and unit price.
          Existing items are matched by name; new items are created and approved.
        </div>
        <VBtn variant="tonal" prepend-icon="mdi-download" :loading="downloading" @click="downloadTemplate">Download template</VBtn>
      </div>

      <VFileInput
        v-model="fileInput"
        label="Filled-in template (.xlsx)"
        accept=".xlsx"
        prepend-icon=""
        prepend-inner-icon="mdi-microsoft-excel"
        show-size
        :loading="checking"
        :error-messages="fileError ? [fileError] : []"
      />

      <template v-if="preview">
        <!-- Summary -->
        <div class="d-flex flex-wrap ga-2 my-4">
          <VChip variant="tonal" color="primary" prepend-icon="mdi-format-list-numbered">{{ preview.rows }} rows</VChip>
          <VChip variant="tonal" color="primary" prepend-icon="mdi-package-variant">{{ preview.units }} inventory records</VChip>
          <VChip variant="tonal" color="success" prepend-icon="mdi-cash">GHS {{ money(preview.totalValue) }}</VChip>
          <VChip v-if="preview.itemsToCreate.length" variant="tonal" color="success" prepend-icon="mdi-plus">{{ preview.itemsToCreate.length }} new item{{ preview.itemsToCreate.length > 1 ? 's' : '' }}</VChip>
          <VChip v-if="preview.itemsToApprove.length" variant="tonal" color="warning" prepend-icon="mdi-check">{{ preview.itemsToApprove.length }} to approve</VChip>
          <VChip v-if="preview.vendorsToCreate.length" variant="tonal" color="info" prepend-icon="mdi-store-plus-outline">{{ preview.vendorsToCreate.length }} new vendor{{ preview.vendorsToCreate.length > 1 ? 's' : '' }}</VChip>
        </div>

        <!-- Errors block the import -->
        <template v-if="hasErrors">
          <VAlert type="error" variant="tonal" density="compact" class="mb-2">
            Fix {{ preview.errors.length }} problem{{ preview.errors.length > 1 ? 's' : '' }} in the sheet, then choose the file again. Nothing has been saved.
          </VAlert>
          <VDataTable :headers="issueHeaders" :items="preview.errors" :items-per-page="-1" hide-default-footer density="compact" class="mb-4" />
        </template>

        <VAlert v-else type="success" variant="tonal" density="compact" class="mb-2">
          The sheet looks good. Check the rows below, then click Import.
        </VAlert>

        <template v-if="preview.warnings.length">
          <div class="text-body-2 font-weight-medium mt-2 mb-1">Notes</div>
          <ul class="text-body-2 text-medium-emphasis mb-4 ps-4">
            <li v-for="w in preview.warnings" :key="`${w.row}-${w.message}`">Row {{ w.row }}: {{ w.message }}</li>
          </ul>
        </template>

        <div v-if="preview.itemsToCreate.length" class="text-body-2 mb-1">
          <strong>New items:</strong> {{ preview.itemsToCreate.join(', ') }}
        </div>
        <div v-if="preview.vendorsToCreate.length" class="text-body-2 mb-3">
          <strong>New vendors:</strong> {{ preview.vendorsToCreate.join(', ') }}
        </div>

        <template v-if="!hasErrors && preview.preview.length">
          <div class="text-body-2 font-weight-medium mb-1">
            Rows{{ preview.rows > preview.preview.length ? ` (first ${preview.preview.length} of ${preview.rows})` : '' }}
          </div>
          <VDataTable :headers="previewHeaders" :items="preview.preview" :items-per-page="-1" hide-default-footer density="compact" class="text-no-wrap">
            <template #item.name="{ item }">
              {{ item.name }}
              <VChip size="x-small" variant="tonal" :color="itemColor(item.item)" class="ms-1">{{ itemLabel(item.item) }}</VChip>
            </template>
            <template #item.unit_price="{ item }">{{ money(item.unit_price) }}</template>
            <template #item.vendor="{ item }">{{ item.vendor ?? '—' }}</template>
            <template #item.location="{ item }">{{ item.location ?? '—' }}</template>
            <template #item.purchased_at="{ item }">{{ new Date(item.purchased_at).toLocaleDateString() }}</template>
          </VDataTable>
        </template>
      </template>
    </template>
  </AppDialog>
</template>
