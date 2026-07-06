<template>
  <div class="restocking">
    <div class="page-header">
      <h2>{{ t('restocking.title') }}</h2>
      <p>{{ t('restocking.description') }}</p>
    </div>

    <div v-if="loading && !recommendations.length" class="loading">{{ t('common.loading') }}</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <div v-if="orderSuccessMessage" class="banner success-banner">{{ orderSuccessMessage }}</div>
      <div v-if="orderErrorMessage" class="banner error-banner">{{ orderErrorMessage }}</div>

      <div class="card budget-card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.budgetLabel') }}</h3>
        </div>
        <div class="budget-controls">
          <div class="budget-readout">{{ currencySymbol }}{{ budget.toLocaleString() }}</div>
          <input
            type="range"
            min="0"
            max="100000"
            step="1000"
            v-model.number="budget"
            class="budget-slider"
          />
        </div>
      </div>

      <div class="stats-grid">
        <div class="stat-card">
          <div class="stat-label">{{ t('restocking.itemsRecommended') }}</div>
          <div class="stat-value">{{ recommendations.length }}</div>
        </div>
        <div class="stat-card info">
          <div class="stat-label">{{ t('restocking.totalCost') }}</div>
          <div class="stat-value">{{ currencySymbol }}{{ totalCost.toLocaleString() }}</div>
        </div>
        <div class="stat-card success">
          <div class="stat-label">{{ t('restocking.remainingBudget') }}</div>
          <div class="stat-value">{{ currencySymbol }}{{ remainingBudget.toLocaleString() }}</div>
        </div>
      </div>

      <div class="card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.recommendedItems') }} ({{ recommendations.length }})</h3>
          <button
            class="place-order-btn"
            :disabled="!recommendations.length || placingOrder"
            @click="placeOrder"
          >
            {{ placingOrder ? t('restocking.placingOrder') : t('restocking.placeOrder') }}
          </button>
        </div>

        <p v-if="itemsNotAffordable > 0" class="over-budget-note">
          {{ t('restocking.overBudget', { count: itemsNotAffordable }) }}
        </p>

        <div v-if="!recommendations.length" class="empty-state">
          {{ t('restocking.noRecommendations') }}
        </div>
        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th>{{ t('restocking.table.sku') }}</th>
                <th>{{ t('restocking.table.item') }}</th>
                <th>{{ t('restocking.table.category') }}</th>
                <th>{{ t('restocking.table.currentStock') }}</th>
                <th>{{ t('restocking.table.forecastedDemand') }}</th>
                <th>{{ t('restocking.table.recommendedQty') }}</th>
                <th>{{ t('restocking.table.unitCost') }}</th>
                <th>{{ t('restocking.table.totalCost') }}</th>
                <th>{{ t('restocking.table.urgency') }}</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="rec in recommendations" :key="rec.sku">
                <td>{{ rec.sku }}</td>
                <td>{{ translateProductName(rec.name) }}</td>
                <td>{{ rec.category }}</td>
                <td>
                  {{ rec.current_stock }}
                  <span v-if="rec.below_reorder_point" class="badge danger below-reorder-badge">
                    {{ t('restocking.belowReorderPoint') }}
                  </span>
                </td>
                <td>{{ rec.forecasted_demand }}</td>
                <td>{{ rec.recommended_quantity }}</td>
                <td>{{ currencySymbol }}{{ rec.unit_cost.toLocaleString() }}</td>
                <td>{{ currencySymbol }}{{ rec.total_cost.toLocaleString() }}</td>
                <td>
                  <span :class="['badge', rec.urgency]">{{ t(`priority.${rec.urgency}`) }}</span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch, onBeforeUnmount } from 'vue'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'

const { t, currentCurrency, translateProductName } = useI18n()

const currencySymbol = computed(() => {
  return currentCurrency.value === 'JPY' ? '¥' : '$'
})

const budget = ref(25000)
const recommendations = ref([])
const totalCost = ref(0)
const remainingBudget = ref(0)
const itemsNotAffordable = ref(0)

const loading = ref(true)
const error = ref(null)

const placingOrder = ref(false)
const orderSuccessMessage = ref(null)
const orderErrorMessage = ref(null)

let debounceTimer = null

const loadRecommendations = async () => {
  loading.value = true
  error.value = null
  try {
    const response = await api.getRestockRecommendations(budget.value)
    recommendations.value = response.recommendations
    totalCost.value = response.total_cost
    remainingBudget.value = response.remaining_budget
    itemsNotAffordable.value = response.items_not_affordable
  } catch (err) {
    error.value = 'Failed to load recommendations: ' + err.message
  } finally {
    loading.value = false
  }
}

watch(budget, () => {
  orderSuccessMessage.value = null
  orderErrorMessage.value = null
  if (debounceTimer) clearTimeout(debounceTimer)
  debounceTimer = setTimeout(() => {
    loadRecommendations()
  }, 300)
})

onBeforeUnmount(() => {
  if (debounceTimer) clearTimeout(debounceTimer)
})

const placeOrder = async () => {
  if (!recommendations.value.length) return
  placingOrder.value = true
  orderSuccessMessage.value = null
  orderErrorMessage.value = null
  try {
    const order = await api.createRestockOrder({
      budget: budget.value,
      items: recommendations.value.map(r => ({ sku: r.sku, quantity: r.recommended_quantity }))
    })
    orderSuccessMessage.value = t('restocking.orderPlaced', {
      orderNumber: order.order_number,
      days: order.lead_time_days
    })
    await loadRecommendations()
  } catch (err) {
    orderErrorMessage.value = t('restocking.orderFailed')
    console.error(err)
  } finally {
    placingOrder.value = false
  }
}

onMounted(() => loadRecommendations())
</script>

<style scoped>
.budget-card {
  margin-bottom: 1.5rem;
}

.budget-controls {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.budget-readout {
  font-size: 2rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

.budget-slider {
  width: 100%;
  height: 6px;
  border-radius: 3px;
  accent-color: #2563eb;
  cursor: pointer;
}

.place-order-btn {
  background: #2563eb;
  color: white;
  border: none;
  padding: 0.625rem 1.25rem;
  border-radius: 6px;
  font-weight: 600;
  font-size: 0.875rem;
  cursor: pointer;
  transition: background 0.2s ease;
}

.place-order-btn:hover:not(:disabled) {
  background: #1d4ed8;
}

.place-order-btn:disabled {
  background: #94a3b8;
  cursor: not-allowed;
}

.banner {
  padding: 1rem;
  border-radius: 8px;
  margin-bottom: 1.25rem;
  font-size: 0.938rem;
}

.success-banner {
  background: #d1fae5;
  color: #065f46;
  border: 1px solid #a7f3d0;
}

.error-banner {
  background: #fef2f2;
  color: #991b1b;
  border: 1px solid #fecaca;
}

.over-budget-note {
  color: #92400e;
  font-size: 0.875rem;
  margin-bottom: 0.75rem;
}

.empty-state {
  text-align: center;
  padding: 2rem;
  color: #64748b;
  font-size: 0.938rem;
}

.below-reorder-badge {
  margin-left: 0.5rem;
  font-size: 0.688rem;
  padding: 0.188rem 0.5rem;
}
</style>
