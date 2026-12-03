<script setup>
import { ref, computed, onMounted } from "vue";
import { Printer, ArrowLeft, FileSpreadsheet, FileText, Eye, TrendingUp } from "lucide-vue-next";
import { useStore } from "vuex";
import { useCachedApi } from "@/composables/useCachedApi";
import api from "@/services/api";
import { useToast } from "@/composables/useToast";
import InvoicePrintModal from "@/views/sales/InvoicePrintModal.vue";

const { cachedGet } = useCachedApi();

const toast = useToast();
const store = useStore();

// State
const invoices = ref(store.state.data.journalInvoices || []);
const loading = ref(false);
const error = ref(null);
const currentCompany = ref(null);
const showPrintModal = ref(false);
const invoiceToPrint = ref(null);

// Dates - par défaut vide pour afficher tout
const startDate = ref("");
const endDate = ref("");

// Export Excel - par défaut le mois en cours
const toInputDate = (date) => {
  const month = String(date.getMonth() + 1).padStart(2, "0");
  const day = String(date.getDate()).padStart(2, "0");
  return `${date.getFullYear()}-${month}-${day}`;
};
const today = new Date();
const exportStartDate = ref(
  toInputDate(new Date(today.getFullYear(), today.getMonth(), 1)),
);
const exportEndDate = ref(toInputDate(today));
const exportIncludeUnvalidated = ref(false);
const exporting = ref(false);

// Aperçu des lignes exportées (mêmes colonnes que le fichier Excel)
const exportPreview = ref(null);
const loadingPreview = ref(false);
const exportPreviewPeriod = ref(null);

const isExportPeriodValid = computed(
  () =>
    exportStartDate.value &&
    exportEndDate.value &&
    exportStartDate.value <= exportEndDate.value,
);

// Summary statistics
const summary = computed(() => {
  const list = invoices.value || [];
  return {
    total_invoices: list.length,
    total_amount_tvac: list.reduce(
      (sum, inv) => sum + (parseFloat(inv.invoice_total_amount) || 0),
      0,
    ),
    total_tva: list.reduce(
      (sum, inv) => sum + (parseFloat(inv.invoice_vat_amount) || 0),
      0,
    ),
    total_htva: list.reduce(
      (sum, inv) => sum + (parseFloat(inv.invoice_amount_nvat) || 0),
      0,
    ),
  };
});

// Montants par moyen de paiement (calculés côté serveur sur toute la période)
const paymentTotals = ref([]);
const paymentTotalsSum = computed(() =>
  paymentTotals.value.reduce((sum, row) => sum + row.total, 0),
);

const fetchPaymentTotals = async () => {
  try {
    const params = {};
    if (startDate.value) params.start_date = startDate.value;
    if (endDate.value) params.end_date = endDate.value;
    const response = await cachedGet("/reports/payments-by-method", { params });
    if (response.data.success) paymentTotals.value = response.data.data;
  } catch (err) {
    console.error("Journal: Error fetching payment totals:", err);
  }
};

// Payment types mapping (comme dans la démo)
const TYPE_PAYMENT = {
  1: "Espèces",
  2: "Banque",
  3: "Crédit",
  4: "Autres",
  cash: "Espèces",
  bank: "Banque",
  credit: "Crédit",
  mobile: "Mobile Money",
};

// Invoice type labels
const INVOICE_TYPES = {
  FN: "Facture Normale",
  FA: "Facture Avoir",
  FC: "Facture à Crédit",
  FP: "Proforma",
  RC: "Reçu de Caisse",
};

// Fetch invoices - EXACTEMENT comme InvoicesList
const fetchInvoices = async () => {
  fetchPaymentTotals();
  loading.value = true;
  error.value = null;
  console.log("Journal: Fetching invoices...");
  try {
    const params = { with_items: 1 };

    // Filtres de date optionnels
    if (startDate.value) {
      params.start_date = startDate.value;
    }
    if (endDate.value) {
      params.end_date = endDate.value;
    }

    const response = await cachedGet("/invoices", { params });
    console.log("Journal: API Response:", response.data);

    if (response.data.success) {
      // Exactement comme InvoicesList
      invoices.value = response.data.data.data || response.data.data;
      store.commit("SET_DATA_FIELD", { key: "journalInvoices", value: invoices.value });
      console.log(
        "Journal: Invoices loaded:",
        invoices.value.length,
        "factures",
      );
    } else {
      console.log("Journal: API returned success=false");
    }
  } catch (err) {
    console.error("Journal: Error fetching invoices:", err);
    error.value = "Erreur lors du chargement du journal des factures";
  } finally {
    loading.value = false;
  }
};

// Helpers
const formatPrice = (amount) => {
  if (!amount && amount !== 0) return "0";
  return new Intl.NumberFormat("fr-FR", {
    minimumFractionDigits: 0,
    maximumFractionDigits: 0,
  }).format(amount);
};

const formatDate = (date) => {
  if (!date) return "";
  return new Date(date).toLocaleDateString("fr-FR", {
    day: "2-digit",
    month: "2-digit",
    year: "numeric",
    hour: "2-digit",
    minute: "2-digit",
  });
};

const getPaymentTypeLabel = (type) => {
  return TYPE_PAYMENT[type] || type || "Espèces";
};

const getInvoiceTypeLabel = (type) => {
  return INVOICE_TYPES[type] || type || "";
};

// Print page
const printPage = () => {
  window.print();
};

const fetchCompany = async () => {
  try {
    const response = await cachedGet("/companies");
    if (response.data?.success && response.data.data?.data?.length > 0) {
      currentCompany.value = response.data.data.data[0];
    }
  } catch (e) {
    console.error("Error fetching company", e);
  }
};

// Même aperçu/impression que l'historique des ventes (Sales)
const printInvoice = async (invoice) => {
  try {
    const response = await cachedGet(`/invoices/${invoice.id}`);
    invoiceToPrint.value = response.data?.data ?? invoice;
    showPrintModal.value = true;
  } catch (err) {
    console.error("Error fetching invoice for print:", err);
    toast.error("Erreur lors de la récupération de la facture");
  }
};

const closePrintModal = () => {
  showPrintModal.value = false;
  invoiceToPrint.value = null;
};

// Colonnes de l'export (liste fournie par l'API) et choix de l'utilisateur
const AMOUNT_COLUMNS = ["unit_price_htva", "amount_htva", "tva", "amount_tvac"];
const TOTAL_COLUMNS = ["amount_htva", "tva", "amount_tvac"];
const NUMERIC_COLUMNS = ["quantity", ...AMOUNT_COLUMNS];
const COLUMNS_STORAGE_KEY = "journal.exportColumns";

const availableColumns = ref([]);
const selectedColumns = ref(null);
const exportFormat = ref("xlsx");

const readStoredColumns = () => {
  try {
    const stored = JSON.parse(localStorage.getItem(COLUMNS_STORAGE_KEY));
    return Array.isArray(stored) ? stored : null;
  } catch {
    return null;
  }
};

const storeColumns = () => {
  try {
    localStorage.setItem(COLUMNS_STORAGE_KEY, JSON.stringify(selectedColumns.value));
  } catch {
    /* stockage indisponible : le choix n'est simplement pas mémorisé */
  }
};

// Colonnes affichées/exportées, toujours dans l'ordre du fichier
const visibleColumns = computed(() =>
  availableColumns.value.filter((col) => (selectedColumns.value || []).includes(col.key)),
);

const toggleAllColumns = (checked) => {
  selectedColumns.value = checked ? availableColumns.value.map((c) => c.key) : [];
  storeColumns();
};

const hasSelectedColumns = computed(() => visibleColumns.value.length > 0);

const cellText = (key, row) => {
  if (key === "date") return formatDate(row.date);
  if (AMOUNT_COLUMNS.includes(key)) return formatAmount(row[key]);
  return row[key] ?? "";
};

const footerText = (key, index) => {
  if (TOTAL_COLUMNS.includes(key)) return formatAmount(exportPreview.value.totals[key]);
  return index === 0 ? "TOTAL" : "";
};

const exportSales = async () => {
  if (!hasSelectedColumns.value) {
    toast.error("Choisissez au moins une colonne à exporter");
    return;
  }
  exporting.value = true;
  try {
    const params = {
      ...exportParams(),
      format: exportFormat.value,
      columns: visibleColumns.value.map((c) => c.key),
    };

    // Pas de cachedGet ici : il ne transmet pas responseType et lirait le
    // fichier binaire comme du texte, ce qui le rend illisible par Excel.
    const response = await api.get("/export/sales", {
      params,
      responseType: "blob",
    });

    const url = window.URL.createObjectURL(response.data);
    const link = document.createElement("a");
    link.href = url;
    link.setAttribute(
      "download",
      `ventes_${exportStartDate.value}_au_${exportEndDate.value}.${exportFormat.value}`,
    );
    document.body.appendChild(link);
    link.click();
    link.remove();
    window.URL.revokeObjectURL(url);
  } catch (err) {
    console.error("Journal: Error exporting sales:", err);
    // La réponse d'erreur arrive aussi sous forme de blob
    let message = "Erreur lors de l'export des ventes";
    if (err.response?.status === 404) {
      message = JSON.parse(await err.response.data.text()).message;
    }
    toast.error(message);
  } finally {
    exporting.value = false;
  }
};

const exportParams = () => {
  const params = {
    start_date: exportStartDate.value,
    end_date: exportEndDate.value,
  };
  if (exportIncludeUnvalidated.value) params.include_unvalidated = 1;
  return params;
};

const fetchExportPreview = async () => {
  if (!isExportPeriodValid.value) return null;
  loadingPreview.value = true;
  try {
    const params = exportParams();
    const response = await cachedGet("/export/sales/preview", { params });
    if (response.data.success) {
      exportPreview.value = response.data.data;
      exportPreviewPeriod.value = { ...params };
      availableColumns.value = response.data.data.available_columns || [];
      if (selectedColumns.value === null) {
        const keys = availableColumns.value.map((c) => c.key);
        const stored = readStoredColumns();
        selectedColumns.value = stored ? stored.filter((k) => keys.includes(k)) : keys;
      }
    }
    return exportPreview.value;
  } catch (err) {
    console.error("Journal: Error fetching export preview:", err);
    toast.error("Erreur lors du chargement de l'aperçu des ventes");
    return null;
  } finally {
    loadingPreview.value = false;
  }
};

const formatAmount = (amount) =>
  new Intl.NumberFormat("fr-FR", {
    minimumFractionDigits: 2,
    maximumFractionDigits: 2,
  }).format(Number(amount) || 0);

const formatFrDate = (isoDate) => {
  if (!isoDate) return "";
  const [y, m, d] = isoDate.split("-");
  return `${d}/${m}/${y}`;
};

const escapeHtml = (value) =>
  String(value ?? "")
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;")
    .replace(/"/g, "&quot;");

// Export PDF : document imprimable généré depuis l'aperçu (colonnes choisies),
// à enregistrer en PDF via la boîte d'impression du navigateur.
const exportSalesPdf = async () => {
  if (!hasSelectedColumns.value) {
    toast.error("Choisissez au moins une colonne à exporter");
    return;
  }
  const preview = await fetchExportPreview();
  if (!preview) return;
  if (!preview.rows.length) {
    toast.error("Aucune vente trouvée sur cette période");
    return;
  }

  const columns = visibleColumns.value;
  const numClass = (key) => (NUMERIC_COLUMNS.includes(key) ? ' class="num"' : "");
  const period = `${formatFrDate(exportStartDate.value)} au ${formatFrDate(exportEndDate.value)}`;
  const companyName = currentCompany.value?.tp_name || currentCompany.value?.name || "";
  const headHtml = columns.map((c) => `<th>${escapeHtml(c.label)}</th>`).join("");
  const rowsHtml = preview.rows
    .map(
      (row) =>
        `<tr>${columns
          .map((c) => `<td${numClass(c.key)}>${escapeHtml(cellText(c.key, row))}</td>`)
          .join("")}</tr>`,
    )
    .join("");
  const footHtml = columns
    .map((c, i) => `<td${numClass(c.key)}>${escapeHtml(footerText(c.key, i))}</td>`)
    .join("");

  const html = `<!doctype html><html><head><meta charset="utf-8">
    <title>ventes_${exportStartDate.value}_au_${exportEndDate.value}</title>
    <style>
      @page { size: A4 ${columns.length > 7 ? "landscape" : "portrait"}; margin: 10mm; }
      body { font-family: Arial, sans-serif; font-size: 9px; color: #000; }
      h1 { font-size: 14px; margin: 0 0 2px; }
      .meta { margin-bottom: 8px; font-size: 10px; }
      table { width: 100%; border-collapse: collapse; }
      th, td { border: 1px solid #999; padding: 3px 4px; text-align: left; }
      th { background: #10b981; color: #fff; -webkit-print-color-adjust: exact; print-color-adjust: exact; }
      .num { text-align: right; white-space: nowrap; }
      tfoot td { font-weight: bold; background: #f0f0f0; }
      thead { display: table-header-group; }
      tr { page-break-inside: avoid; }
    </style></head><body>
    <h1>Ventes du ${period}</h1>
    <div class="meta">${escapeHtml(companyName)}${companyName ? " — " : ""}${preview.totals.invoices_count} facture(s)${exportIncludeUnvalidated.value ? " (factures non validées incluses)" : ""}</div>
    <table>
      <thead><tr>${headHtml}</tr></thead>
      <tbody>${rowsHtml}</tbody>
      <tfoot><tr>${footHtml}</tr></tfoot>
    </table></body></html>`;

  const iframe = document.createElement("iframe");
  iframe.style.cssText = "position:fixed;right:0;bottom:0;width:0;height:0;border:0;";
  document.body.appendChild(iframe);
  const doc = iframe.contentWindow.document;
  doc.open();
  doc.write(html);
  doc.close();
  // Le titre du document parent sert de nom de fichier PDF proposé
  const previousTitle = document.title;
  document.title = `ventes_${exportStartDate.value}_au_${exportEndDate.value}`;
  setTimeout(() => {
    iframe.contentWindow.focus();
    iframe.contentWindow.print();
    document.title = previousTitle;
    setTimeout(() => iframe.remove(), 1000);
  }, 250);
};

// Init
onMounted(() => {
  fetchInvoices();
  fetchCompany();
  fetchExportPreview();
});
</script>

<template>
  <div class="container-fluid py-3">
    <!-- Header Navigation -->
    <div class="d-flex justify-content-end align-items-center mb-2 noprint">
      <RouterLink to="/obr-invoices" class="btn btn-secondary btn-sm me-2">
        <ArrowLeft :size="14" class="me-1" />
        OBR Invoices
      </RouterLink>

      <RouterLink to="/obr-mouvements" class="btn btn-secondary btn-sm me-2">
        <ArrowLeft :size="14" class="me-1" />
        OBR Mouvements Stock
      </RouterLink>

      <RouterLink to="/profit" class="btn btn-success btn-sm me-2">
        <TrendingUp :size="14" class="me-1" />
        Voir les bénéfices
      </RouterLink>

      <button class="btn btn-info btn-sm" @click="printPage">
        <Printer :size="14" class="me-1" />
        Imprimer
      </button>
    </div>

    <h5 class="text-center mb-4">Historique des ventes</h5>

    <!-- Filters and Stats Row - comme dans la démo -->
    <div class="row mb-4">
      <!-- Date Filters -->
      <div class="col-md-4">
        <form @submit.prevent="fetchInvoices">
          <div class="row">
            <div class="col-6">
              <label class="small">DU</label>
              <input
                type="date"
                class="form-control form-control-sm"
                v-model="startDate"
              />
            </div>
            <div class="col-6">
              <label class="small">AU</label>
              <input
                type="date"
                class="form-control form-control-sm"
                v-model="endDate"
              />
            </div>
            <div class="col-6 mt-2 noprint">
              <button type="submit" class="btn btn-info btn-sm">Ok</button>
            </div>
          </div>
        </form>
      </div>

      <!-- Stats Table 1 -->
      <div class="col-md-4">
        <table class="table table-sm table-striped mb-0">
          <tbody>
            <tr>
              <th>DATE</th>
              <td>{{ startDate || "Tout" }} - {{ endDate || "Tout" }}</td>
            </tr>
            <tr>
              <th>NOMBRE TOTAL DE FACTURE</th>
              <td class="fw-bold">{{ formatPrice(summary.total_invoices) }}</td>
            </tr>
          </tbody>
        </table>
      </div>

      <!-- Stats Table 2 -->
      <div class="col-md-4">
        <table class="table table-sm table-striped mb-0">
          <tbody>
            <tr>
              <th>MONTANT TOTAL DES FACTURE TVAC</th>
              <td class="text-nowrap fw-bold">
                {{ formatPrice(summary.total_amount_tvac) }}
              </td>
            </tr>
            <tr>
              <th>NOMBRE TOTAL POUR TVA</th>
              <td class="text-nowrap">{{ formatPrice(summary.total_tva) }}</td>
            </tr>
            <tr>
              <th>NOMBRE TOTAL POUR HTVA</th>
              <td class="text-nowrap">{{ formatPrice(summary.total_htva) }}</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- Montant par mode de paiement -->
    <div class="card mb-4">
      <div class="card-body py-3">
        <h6 class="card-title mb-3">Montant par mode de paiement</h6>
        <table class="table table-sm table-bordered mb-0">
          <thead class="table-light">
            <tr>
              <th>MODE DE PAIEMENT</th>
              <th>MOYEN</th>
              <th class="text-end">NOMBRE DE FACTURES</th>
              <th class="text-end">MONTANT TVAC</th>
            </tr>
          </thead>
          <tbody>
            <tr v-if="paymentTotals.length === 0">
              <td colspan="4" class="text-center text-muted">Aucune vente pour cette période</td>
            </tr>
            <tr
              v-for="row in paymentTotals"
              :key="`${row.payment_type}-${row.payment_method_id}`"
            >
              <td>{{ row.payment_type_label }}</td>
              <td>{{ row.payment_method_name || "-" }}</td>
              <td class="text-end">{{ formatPrice(row.invoices_count) }}</td>
              <td class="text-end fw-bold text-nowrap">{{ formatPrice(row.total) }}</td>
            </tr>
          </tbody>
          <tfoot v-if="paymentTotals.length" class="table-light fw-bold">
            <tr>
              <td colspan="3">TOTAL</td>
              <td class="text-end text-nowrap">{{ formatPrice(paymentTotalsSum) }}</td>
            </tr>
          </tfoot>
        </table>
      </div>
    </div>

    <!-- Export Excel -->
    <div class="card mb-4 noprint">
      <div class="card-body py-3">
        <h6 class="card-title mb-3">
          <FileSpreadsheet :size="16" class="me-1" />
          Exporter les ventes (Excel / PDF)
        </h6>
        <form class="row g-2 align-items-end" @submit.prevent="fetchExportPreview">
          <div class="col-6 col-md-2">
            <label class="small" for="export-start-date">DU</label>
            <input
              id="export-start-date"
              type="date"
              class="form-control form-control-sm"
              v-model="exportStartDate"
            />
          </div>
          <div class="col-6 col-md-2">
            <label class="small" for="export-end-date">AU</label>
            <input
              id="export-end-date"
              type="date"
              class="form-control form-control-sm"
              v-model="exportEndDate"
            />
          </div>
          <div class="col-12 col-md-auto">
            <div class="form-check mb-1">
              <input
                id="export-include-unvalidated"
                type="checkbox"
                class="form-check-input"
                v-model="exportIncludeUnvalidated"
              />
              <label class="form-check-label small" for="export-include-unvalidated">
                Inclure les factures non validées
              </label>
            </div>
          </div>
          <div class="col-12 col-md-auto d-flex flex-wrap gap-2">
            <button
              type="submit"
              class="btn btn-info btn-sm"
              :disabled="!isExportPeriodValid || loadingPreview"
            >
              <Eye :size="14" class="me-1" />
              {{ loadingPreview ? "Chargement..." : "Afficher" }}
            </button>
            <button
              type="button"
              class="btn btn-success btn-sm"
              :disabled="!isExportPeriodValid || exporting || !hasSelectedColumns"
              @click="exportSales"
            >
              <FileSpreadsheet :size="14" class="me-1" />
              {{ exporting ? "Export en cours..." : "Excel" }}
            </button>
            <button
              type="button"
              class="btn btn-danger btn-sm"
              :disabled="!isExportPeriodValid || loadingPreview || !hasSelectedColumns"
              @click="exportSalesPdf"
            >
              <FileText :size="14" class="me-1" />
              PDF
            </button>
          </div>
        </form>

        <!-- Choix du format et des colonnes -->
        <div class="row g-2 mt-1">
          <div class="col-12 col-md-3">
            <label class="small" for="export-format">Format Excel</label>
            <select id="export-format" v-model="exportFormat" class="form-select form-select-sm">
              <option value="xlsx">.xlsx — Excel 2007 et plus récent</option>
              <option value="xls">.xls — Excel 97-2003 (anciennes versions)</option>
            </select>
          </div>
          <div v-if="availableColumns.length" class="col-12 col-md-9">
            <div class="small mb-1 d-flex align-items-center gap-2">
              Colonnes à exporter
              <span class="text-muted">({{ visibleColumns.length }}/{{ availableColumns.length }})</span>
              <button type="button" class="btn btn-link btn-sm p-0" @click="toggleAllColumns(true)">Tout</button>
              <button type="button" class="btn btn-link btn-sm p-0" @click="toggleAllColumns(false)">Aucune</button>
            </div>
            <div class="d-flex flex-wrap column-gap-3">
              <div v-for="col in availableColumns" :key="col.key" class="form-check form-check-inline me-0">
                <input
                  :id="`export-col-${col.key}`"
                  type="checkbox"
                  class="form-check-input"
                  :value="col.key"
                  v-model="selectedColumns"
                  @change="storeColumns"
                />
                <label class="form-check-label small" :for="`export-col-${col.key}`">{{ col.label }}</label>
              </div>
            </div>
          </div>
        </div>

        <!-- Aperçu des ventes exportées -->
        <div v-if="exportPreview" class="mt-3">
          <div class="small text-muted mb-2">
            Période du {{ formatFrDate(exportPreviewPeriod?.start_date) }} au
            {{ formatFrDate(exportPreviewPeriod?.end_date) }} —
            {{ exportPreview.totals.invoices_count }} facture(s),
            {{ exportPreview.rows.length }} ligne(s)
          </div>
          <div v-if="!hasSelectedColumns" class="alert alert-warning py-2 small mb-0">
            Choisissez au moins une colonne à exporter.
          </div>
          <div v-else class="table-responsive export-preview">
            <table class="table table-sm table-bordered table-hover mb-0">
              <thead class="export-preview-head">
                <tr>
                  <th
                    v-for="col in visibleColumns"
                    :key="col.key"
                    :class="{ 'text-end': NUMERIC_COLUMNS.includes(col.key) }"
                  >{{ col.label }}</th>
                </tr>
              </thead>
              <tbody>
                <tr v-if="exportPreview.rows.length === 0">
                  <td :colspan="visibleColumns.length" class="text-center text-muted">
                    Aucune vente trouvée sur cette période
                  </td>
                </tr>
                <tr v-for="(row, idx) in exportPreview.rows" :key="idx">
                  <td
                    v-for="col in visibleColumns"
                    :key="col.key"
                    :class="{
                      'text-end': NUMERIC_COLUMNS.includes(col.key),
                      'text-nowrap': NUMERIC_COLUMNS.includes(col.key) || ['date', 'invoice_number'].includes(col.key),
                    }"
                  >
                    <span
                      v-if="col.key === 'status'"
                      class="badge"
                      :class="row.status === 'Validée' ? 'bg-success' : 'bg-warning text-dark'"
                    >{{ row.status }}</span>
                    <template v-else>{{ cellText(col.key, row) }}</template>
                  </td>
                </tr>
              </tbody>
              <tfoot v-if="exportPreview.rows.length" class="table-light fw-bold">
                <tr>
                  <td
                    v-for="(col, i) in visibleColumns"
                    :key="col.key"
                    :class="{ 'text-end text-nowrap': NUMERIC_COLUMNS.includes(col.key) }"
                  >{{ footerText(col.key, i) }}</td>
                </tr>
              </tfoot>
            </table>
          </div>
        </div>
      </div>
    </div>

    <!-- Error Alert -->
    <div v-if="error" class="alert alert-danger alert-dismissible mb-3">
      {{ error }}
      <button type="button" class="btn-close" @click="error = null"></button>
    </div>

    <!-- Main Table - exactement comme la démo -->
    <table class="table table-sm">
      <thead class="table-dark">
        <tr>
          <th scope="col">#</th>
          <th scope="col">PRODUITS</th>
          <th scope="col">MONTANT</th>
          <th scope="col" class="noprint">MODE DE PAIEMENT</th>
          <th scope="col" class="noprint">TYPE DE FACTURE</th>
          <th scope="col">TVA</th>
          <th scope="col" class="noprint">Action</th>
        </tr>
      </thead>
      <tbody>
        <tr v-if="invoices.length === 0">
          <td colspan="7" class="text-center py-4 text-muted">
            Aucune facture trouvée
          </td>
        </tr>
        <tr v-for="invoice in invoices" :key="invoice.id">
          <th scope="row">{{ invoice.id }}</th>

          <!-- PRODUITS - comme dans la démo -->
          <td>
            <ul class="list-unstyled mb-0">
              <li
                v-for="(item, idx) in invoice.invoice_items ||
                invoice.invoiceItems ||
                []"
                :key="idx"
              >
                {{ item.item_designation || item.product?.item_designation }} | Qte :
                {{ item.item_quantity }} | PRIX :
                {{ formatPrice(item.item_price) }}
              </li>
              <li
                v-if="
                  !(invoice.invoice_items || invoice.invoiceItems || []).length
                "
                class="text-muted"
              >
                (Voir détails)
              </li>
              <li class="text-center border-top mt-2 pt-2">
                {{ formatDate(invoice.invoice_date || invoice.created_at) }}
              </li>
              <li>
                Client :
                <b>{{
                  invoice.customer?.customer_name ||
                  invoice.customer_name ||
                  "Client Anonyme"
                }}</b>
                &nbsp;&nbsp;&nbsp; Vendu par :
                <b>{{ invoice.user?.name || "Inconnu" }}</b>
              </li>
            </ul>
          </td>

          <!-- MONTANT -->
          <td class="text-nowrap">
            {{ formatPrice(invoice.invoice_total_amount) }}
          </td>

          <!-- MODE DE PAIEMENT -->
          <td class="noprint">
            {{ getPaymentTypeLabel(invoice.payment_type) }}
            <div v-if="invoice.payment_method?.name" class="small text-muted">
              {{ invoice.payment_method.name }}
            </div>
          </td>

          <!-- TYPE DE FACTURE -->
          <td class="noprint">
            {{ getInvoiceTypeLabel(invoice.invoice_type) }}
          </td>

          <!-- TVA -->
          <td class="text-nowrap">
            {{ formatPrice(invoice.invoice_vat_amount) }}
          </td>

          <!-- Action -->
          <td class="noprint">
            <button
              class="btn btn-sm btn-success"
              @click="printInvoice(invoice)"
              title="Imprimer"
            >
              <Printer :size="14" />
            </button>
          </td>
        </tr>
      </tbody>
    </table>

    <InvoicePrintModal
      :show="showPrintModal"
      :invoice="invoiceToPrint"
      :company="currentCompany"
      @close="closePrintModal"
    />
  </div>
</template>

<style scoped>
.animate-spin {
  animation: spin 1s linear infinite;
}

@keyframes spin {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

/* Style d'impression - cacher les éléments noprint */
@media print {
  .noprint {
    display: none !important;
  }

  .container-fluid {
    padding: 0 !important;
  }

  .table {
    font-size: 11px;
  }
}

/* Style pour les liens comme dans la démo */
a {
  color: #333;
}

a:hover {
  color: #007bff;
}

.table th {
  white-space: nowrap;
}

.export-preview {
  max-height: 420px;
  overflow-y: auto;
  font-size: 0.85rem;
}

.export-preview-head th {
  position: sticky;
  top: 0;
  background: #10b981;
  color: #fff;
  z-index: 1;
}
</style>
