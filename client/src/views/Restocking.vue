<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking</h2>
      <p>Allocate budget against demand-driven restock recommendations</p>
    </div>

    <!-- Budget Card -->
    <div class="card budget-card">
      <div class="budget-header">
        <span class="stat-label">Available Budget</span>
        <span class="budget-value">${{ budget.toLocaleString() }}</span>
      </div>
      <input type="range" min="1000" max="500000" step="1000" v-model.number="budget" class="budget-slider" />
      <div class="budget-stats">
        <div class="stat-card">
          <div class="stat-label">Selected</div>
          <div class="stat-value">${{ totalSelectedCost.toLocaleString() }}</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">Remaining</div>
          <div class="stat-value">${{ budgetRemaining.toLocaleString() }}</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">Items</div>
          <div class="stat-value">{{ affordableRecommendations.length }}</div>
        </div>
      </div>
      <!-- Budget utilization progress bar -->
      <div class="utilization-bar-track">
        <div class="utilization-bar-fill" :style="{ width: budgetUtilization + '%' }"></div>
      </div>
      <div class="utilization-label">{{ budgetUtilization.toFixed(1) }}% budget utilized</div>
    </div>

    <!-- Success banner -->
    <div v-if="submitSuccess" class="success-banner">
      Purchase order submitted successfully. Navigate to Orders to view it.
    </div>

    <!-- Submit error -->
    <div v-if="submitError" class="error">{{ submitError }}</div>

    <!-- Loading / error / table -->
    <div v-if="loading" class="loading">Loading recommendations...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else class="card">
      <div class="card-header">
        <h3 class="card-title">Recommendations ({{ affordableRecommendations.length }} of {{ recommendations.length }} within budget)</h3>
        <button
          class="place-order-btn"
          :disabled="affordableRecommendations.length === 0 || submitting"
          @click="placeOrder"
        >
          {{ submitting ? 'Submitting...' : 'Place Order' }}
        </button>
      </div>
      <div class="table-container">
        <table>
          <thead>
            <tr>
              <th>SKU</th>
              <th>Name</th>
              <th>Trend</th>
              <th>Priority</th>
              <th>Current</th>
              <th>Forecast</th>
              <th>Qty</th>
              <th>Unit Cost</th>
              <th>Total Cost</th>
              <th>Included</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="rec in recommendations" :key="rec.id" :class="{ 'row-excluded': !isAffordable(rec) }">
              <td><strong>{{ rec.item_sku }}</strong></td>
              <td>{{ rec.item_name }}</td>
              <td><span :class="['badge', rec.trend]">{{ rec.trend }}</span></td>
              <td><span :class="['badge', rec.priority]">{{ rec.priority }}</span></td>
              <td>{{ rec.current_demand.toLocaleString() }}</td>
              <td>{{ rec.forecasted_demand.toLocaleString() }}</td>
              <td>{{ rec.order_qty.toLocaleString() }}</td>
              <td>${{ rec.unit_cost.toFixed(2) }}</td>
              <td>${{ rec.total_cost.toLocaleString() }}</td>
              <td>
                <span v-if="isAffordable(rec)" class="badge success">Yes</span>
                <span v-else class="badge" style="background:#f1f5f9;color:#94a3b8;">No</span>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const recommendations = ref([])
    const loading = ref(false)
    const error = ref(null)
    const budget = ref(50000)
    const submitting = ref(false)
    const submitSuccess = ref(false)
    const submitError = ref(null)

    // Greedy allocation: iterate recommendations as returned (high-priority first,
    // then by total_cost desc within tier), include each item if it fits in remaining budget
    const affordableRecommendations = computed(() => {
      let remaining = budget.value
      const included = []
      for (const item of recommendations.value) {
        if (item.total_cost <= remaining) {
          included.push(item)
          remaining -= item.total_cost
        }
      }
      return included
    })

    const affordableIds = computed(() => {
      return new Set(affordableRecommendations.value.map(r => r.id))
    })

    const totalSelectedCost = computed(() => {
      return affordableRecommendations.value.reduce((sum, item) => sum + item.total_cost, 0)
    })

    const budgetRemaining = computed(() => {
      return budget.value - totalSelectedCost.value
    })

    const budgetUtilization = computed(() => {
      if (budget.value === 0) return 0
      return Math.min(100, (totalSelectedCost.value / budget.value) * 100)
    })

    const isAffordable = (rec) => {
      return affordableIds.value.has(rec.id)
    }

    const loadRecommendations = async () => {
      loading.value = true
      error.value = null
      try {
        const data = await api.getRestockingRecommendations()
        recommendations.value = data
      } catch (err) {
        error.value = 'Failed to load recommendations'
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      submitting.value = true
      submitError.value = null
      try {
        await api.createRestockingOrder({
          items: affordableRecommendations.value,
          total_cost: totalSelectedCost.value,
          budget: budget.value
        })
        submitSuccess.value = true
      } catch (err) {
        submitError.value = 'Failed to submit order. Please try again.'
        console.error(err)
      } finally {
        submitting.value = false
      }
    }

    onMounted(() => loadRecommendations())

    return {
      recommendations,
      loading,
      error,
      budget,
      submitting,
      submitSuccess,
      submitError,
      affordableRecommendations,
      totalSelectedCost,
      budgetRemaining,
      budgetUtilization,
      isAffordable,
      loadRecommendations,
      placeOrder
    }
  }
}
</script>

<style scoped>
.budget-card {
  margin-bottom: 1.25rem;
}

.budget-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.75rem;
}

.budget-value {
  font-size: 1.5rem;
  font-weight: 700;
  color: #0f172a;
}

.budget-slider {
  width: 100%;
  margin: 0.5rem 0 1rem;
  accent-color: #2563eb;
}

.budget-stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
  margin-bottom: 1rem;
}

.utilization-bar-track {
  height: 8px;
  background: #e2e8f0;
  border-radius: 4px;
  overflow: hidden;
  margin-bottom: 0.375rem;
}

.utilization-bar-fill {
  height: 100%;
  background: #2563eb;
  border-radius: 4px;
  transition: width 0.3s ease;
}

.utilization-label {
  font-size: 0.813rem;
  color: #64748b;
}

.success-banner {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  color: #065f46;
  padding: 0.875rem 1rem;
  border-radius: 8px;
  margin-bottom: 1.25rem;
  font-size: 0.938rem;
}

.place-order-btn {
  background: #2563eb;
  color: white;
  border: none;
  padding: 0.5rem 1.25rem;
  border-radius: 6px;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}

.place-order-btn:hover:not(:disabled) {
  background: #1d4ed8;
}

.place-order-btn:disabled {
  background: #94a3b8;
  cursor: not-allowed;
}

.row-excluded {
  opacity: 0.45;
}
</style>
