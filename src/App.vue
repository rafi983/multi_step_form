<template>
  <div class="page">
    <main class="card">
      <aside class="sidebar" aria-label="Form steps">
        <ol class="steps">
          <li v-for="(item, index) in steps" :key="item.title" class="step-item">
            <span class="step-number" :class="{ active: step === index + 1 }">{{ index + 1 }}</span>
            <div class="step-copy">
              <span class="step-label">Step {{ index + 1 }}</span>
              <span class="step-title">{{ item.title }}</span>
            </div>
          </li>
        </ol>
      </aside>

      <section class="content">
        <form v-if="step !== 5" class="form-shell" @submit.prevent="handleNext">
          <header>
            <h1>{{ steps[step - 1].heading }}</h1>
            <p>{{ steps[step - 1].description }}</p>
          </header>

          <div v-if="step === 1" class="panel panel-info">
            <label>
              <span class="field-top">
                <span>Name</span>
                <span v-if="errors.name" class="error-text">{{ errors.name }}</span>
              </span>
              <input
                v-model.trim="form.name"
                :class="{ error: errors.name }"
                type="text"
                name="name"
                placeholder="e.g. Stephen King"
                @input="errors.name = ''"
              >
            </label>

            <label>
              <span class="field-top">
                <span>Email Address</span>
                <span v-if="errors.email" class="error-text">{{ errors.email }}</span>
              </span>
              <input
                v-model.trim="form.email"
                :class="{ error: errors.email }"
                type="email"
                name="email"
                placeholder="e.g. stephenking@lorem.com"
                @input="errors.email = ''"
              >
            </label>

            <label>
              <span class="field-top">
                <span>Phone Number</span>
                <span v-if="errors.phone" class="error-text">{{ errors.phone }}</span>
              </span>
              <input
                v-model.trim="form.phone"
                :class="{ error: errors.phone }"
                type="tel"
                name="phone"
                placeholder="e.g. +1 234 567 890"
                @input="errors.phone = ''"
              >
            </label>
          </div>

          <div v-if="step === 2" class="panel panel-plans">
            <div class="plans-grid">
              <label
                v-for="plan in plans"
                :key="plan.id"
                class="plan-option"
                :class="{ selected: form.plan === plan.id }"
              >
                <input v-model="form.plan" type="radio" name="plan" :value="plan.id">
                <img :src="plan.icon" :alt="plan.name">
                <div>
                  <h2>{{ plan.name }}</h2>
                  <p>{{ formatPrice(plan.priceMonthly) }}</p>
                  <span v-if="form.billing === 'yearly'" class="free-months">2 months free</span>
                </div>
              </label>
            </div>

            <div class="billing-toggle">
              <span :class="{ active: form.billing === 'monthly' }">Monthly</span>
              <button
                type="button"
                class="switch"
                aria-label="Toggle billing"
                @click="toggleBilling"
              >
                <span :class="{ yearly: form.billing === 'yearly' }" />
              </button>
              <span :class="{ active: form.billing === 'yearly' }">Yearly</span>
            </div>
          </div>

          <div v-if="step === 3" class="panel panel-addons">
            <label
              v-for="addon in addons"
              :key="addon.id"
              class="addon-option"
              :class="{ selected: form.addons.includes(addon.id) }"
            >
              <input
                type="checkbox"
                :checked="form.addons.includes(addon.id)"
                @change="toggleAddon(addon.id)"
              >
              <div>
                <h2>{{ addon.name }}</h2>
                <p>{{ addon.description }}</p>
              </div>
              <span class="addon-price">+{{ formatPrice(addon.priceMonthly) }}</span>
            </label>
          </div>

          <div v-if="step === 4" class="panel panel-summary">
            <div class="summary-box">
              <div class="summary-head">
                <div>
                  <h2>{{ selectedPlan.name }} ({{ billingLabel }})</h2>
                  <button type="button" class="change-link" @click="step = 2">Change</button>
                </div>
                <strong>{{ formatPrice(selectedPlan.priceMonthly) }}</strong>
              </div>

              <div class="summary-addons">
                <p v-if="selectedAddons.length === 0" class="empty-addons">No add-ons selected</p>
                <div v-for="addon in selectedAddons" :key="addon.id" class="summary-addon">
                  <span>{{ addon.name }}</span>
                  <strong>+{{ formatPrice(addon.priceMonthly) }}</strong>
                </div>
              </div>
            </div>

            <div class="summary-total">
              <span>Total (per {{ form.billing === 'monthly' ? 'month' : 'year' }})</span>
              <strong>+${{ total }}/{{ form.billing === 'monthly' ? 'mo' : 'yr' }}</strong>
            </div>
          </div>

          <div class="actions desktop-actions">
            <button v-if="step > 1" type="button" class="btn-link" @click="step -= 1">Go Back</button>
            <button type="submit" class="btn-next" :class="{ confirm: step === 4 }">
              {{ step === 4 ? 'Confirm' : 'Next Step' }}
            </button>
          </div>
        </form>

        <div v-else class="thank-you">
          <img src="../assets/images/icon-thank-you.svg" alt="Thank you icon">
          <h1>Thank you!</h1>
          <p>
            Thanks for confirming your subscription! We hope you have fun using our platform.
            If you ever need support, please feel free to email us at support@loremgaming.com.
          </p>
        </div>
      </section>
    </main>

    <div v-if="step !== 5" class="actions mobile-actions">
      <button v-if="step > 1" type="button" class="btn-link" @click="step -= 1">Go Back</button>
      <button type="button" class="btn-next" :class="{ confirm: step === 4 }" @click="handleNext">
        {{ step === 4 ? 'Confirm' : 'Next Step' }}
      </button>
    </div>
  </div>
</template>

<script>
import advancedIcon from '../assets/images/icon-advanced.svg';
import arcadeIcon from '../assets/images/icon-arcade.svg';
import proIcon from '../assets/images/icon-pro.svg';

export default {
  name: 'App',
  data() {
    return {
      step: 1,
      form: {
        name: '',
        email: '',
        phone: '',
        plan: 'arcade',
        billing: 'monthly',
        addons: ['online', 'storage']
      },
      errors: {
        name: '',
        email: '',
        phone: ''
      },
      steps: [
        {
          title: 'Your Info',
          heading: 'Personal info',
          description: 'Please provide your name, email address, and phone number.'
        },
        {
          title: 'Select Plan',
          heading: 'Select your plan',
          description: 'You have the option of monthly or yearly billing.'
        },
        {
          title: 'Add-Ons',
          heading: 'Pick add-ons',
          description: 'Add-ons help enhance your gaming experience.'
        },
        {
          title: 'Summary',
          heading: 'Finishing up',
          description: 'Double-check everything looks OK before confirming.'
        }
      ],
      plans: [
        {
          id: 'arcade',
          name: 'Arcade',
          priceMonthly: 9,
          icon: arcadeIcon
        },
        {
          id: 'advanced',
          name: 'Advanced',
          priceMonthly: 12,
          icon: advancedIcon
        },
        {
          id: 'pro',
          name: 'Pro',
          priceMonthly: 15,
          icon: proIcon
        }
      ],
      addons: [
        {
          id: 'online',
          name: 'Online service',
          description: 'Access to multiplayer games',
          priceMonthly: 1
        },
        {
          id: 'storage',
          name: 'Larger storage',
          description: 'Extra 1TB of cloud save',
          priceMonthly: 2
        },
        {
          id: 'profile',
          name: 'Customizable profile',
          description: 'Custom theme on your profile',
          priceMonthly: 2
        }
      ]
    }
  },
  computed: {
    selectedPlan() {
      return this.plans.find((plan) => plan.id === this.form.plan)
    },
    selectedAddons() {
      return this.addons.filter((addon) => this.form.addons.includes(addon.id))
    },
    billingLabel() {
      return this.form.billing === 'monthly' ? 'Monthly' : 'Yearly'
    },
    total() {
      const multiplier = this.form.billing === 'monthly' ? 1 : 10
      const addonTotal = this.selectedAddons.reduce(
        (sum, addon) => sum + (addon.priceMonthly * multiplier),
        0
      )
      return (this.selectedPlan.priceMonthly * multiplier) + addonTotal
    }
  },
  methods: {
    formatPrice(monthlyPrice) {
      const amount = this.form.billing === 'monthly' ? monthlyPrice : monthlyPrice * 10
      const cycle = this.form.billing === 'monthly' ? 'mo' : 'yr'
      return `$${amount}/${cycle}`
    },
    toggleBilling() {
      this.form.billing = this.form.billing === 'monthly' ? 'yearly' : 'monthly'
    },
    toggleAddon(addonId) {
      if (this.form.addons.includes(addonId)) {
        this.form.addons = this.form.addons.filter((id) => id !== addonId)
        return
      }
      this.form.addons = [...this.form.addons, addonId]
    },
    validateStepOne() {
      this.errors.name = this.form.name ? '' : 'This field is required'
      if (!this.form.email) {
        this.errors.email = 'This field is required'
      } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(this.form.email)) {
        this.errors.email = 'Invalid email format'
      } else {
        this.errors.email = ''
      }
      this.errors.phone = this.form.phone ? '' : 'This field is required'
      return !this.errors.name && !this.errors.email && !this.errors.phone
    },
    handleNext() {
      if (this.step === 1 && !this.validateStepOne()) {
        return
      }
      if (this.step === 4) {
        this.step = 5
        return
      }
      this.step += 1
    }
  }
}
</script>

<style>
@font-face {
  font-family: 'Ubuntu';
  src: url('../assets/fonts/Ubuntu-Regular.ttf') format('truetype');
  font-weight: 400;
}

@font-face {
  font-family: 'Ubuntu';
  src: url('../assets/fonts/Ubuntu-Medium.ttf') format('truetype');
  font-weight: 500;
}

@font-face {
  font-family: 'Ubuntu';
  src: url('../assets/fonts/Ubuntu-Bold.ttf') format('truetype');
  font-weight: 700;
}

:root {
  --blue-950: hsl(213, 96%, 18%);
  --purple-600: hsl(243, 100%, 62%);
  --blue-300: hsl(228, 100%, 84%);
  --blue-200: hsl(206, 94%, 87%);
  --red-500: hsl(354, 84%, 57%);
  --grey-500: hsl(231, 11%, 63%);
  --purple-200: hsl(229, 24%, 87%);
  --blue-100: hsl(218, 100%, 97%);
  --blue-50: hsl(231, 100%, 99%);
  --white: hsl(0, 100%, 100%);
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  font-family: 'Ubuntu', sans-serif;
  font-size: 16px;
  background: var(--blue-100);
  color: var(--blue-950);
}

#app {
  min-height: 100vh;
}

.page {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  padding: 0 0 6rem;
}

.card {
  width: 100%;
}

.sidebar {
  background: url('../assets/images/bg-sidebar-mobile.svg') center / cover no-repeat;
  min-height: 172px;
  padding: 2rem 1rem;
}

.steps {
  margin: 0;
  padding: 0;
  list-style: none;
  display: flex;
  justify-content: center;
  gap: 1rem;
}

.step-item {
  display: flex;
  align-items: center;
}

.step-number {
  width: 34px;
  height: 34px;
  border-radius: 50%;
  border: 1px solid var(--white);
  color: var(--white);
  display: inline-flex;
  justify-content: center;
  align-items: center;
  font-weight: 700;
}

.step-number.active {
  background: var(--blue-200);
  border-color: var(--blue-200);
  color: var(--blue-950);
}

.step-copy {
  display: none;
}

.content {
  margin: -4.5rem 1rem 0;
  background: var(--white);
  border-radius: 10px;
  padding: 2rem 1.5rem;
  box-shadow: 0 18px 30px rgba(2, 41, 90, 0.08);
}

.form-shell {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

h1 {
  margin: 0 0 0.5rem;
  font-size: 2rem;
}

p {
  margin: 0;
  color: var(--grey-500);
  line-height: 1.5;
}

.panel {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.panel-info label {
  display: grid;
  gap: 0.4rem;
}

.field-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.9rem;
  font-weight: 500;
}

.error-text {
  color: var(--red-500);
  font-weight: 700;
}

input {
  width: 100%;
  border: 1px solid var(--purple-200);
  border-radius: 8px;
  padding: 0.8rem 0.95rem;
  font: inherit;
  font-weight: 500;
  color: var(--blue-950);
}

input::placeholder {
  color: var(--grey-500);
}

input:focus {
  outline: none;
  border-color: var(--purple-600);
}

input.error {
  border-color: var(--red-500);
}

.plans-grid {
  display: grid;
  gap: 0.75rem;
}

.plan-option {
  border: 1px solid var(--purple-200);
  border-radius: 10px;
  padding: 1rem;
  display: flex;
  gap: 0.9rem;
  align-items: center;
  cursor: pointer;
}

.plan-option input {
  display: none;
}

.plan-option.selected {
  border-color: var(--purple-600);
  background: var(--blue-50);
}

.plan-option img {
  width: 40px;
  height: 40px;
}

.plan-option h2,
.addon-option h2,
.summary-head h2 {
  margin: 0;
  font-size: 1.05rem;
}

.plan-option p,
.addon-option p {
  margin-top: 0.2rem;
}

.free-months {
  margin-top: 0.35rem;
  display: inline-block;
  font-size: 0.8rem;
  color: var(--blue-950);
  font-weight: 500;
}

.billing-toggle {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  background: var(--blue-50);
  border-radius: 8px;
  padding: 0.9rem;
  font-size: 0.9rem;
  font-weight: 700;
  color: var(--grey-500);
}

.billing-toggle .active {
  color: var(--blue-950);
}

.switch {
  width: 38px;
  height: 22px;
  border: 0;
  border-radius: 999px;
  background: var(--blue-950);
  padding: 3px;
  display: flex;
  align-items: center;
  cursor: pointer;
}

.switch span {
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: var(--white);
  transition: transform 0.2s ease;
}

.switch .yearly {
  transform: translateX(16px);
}

.addon-option {
  border: 1px solid var(--purple-200);
  border-radius: 10px;
  padding: 0.95rem;
  display: grid;
  grid-template-columns: auto 1fr auto;
  align-items: center;
  gap: 0.9rem;
  cursor: pointer;
}

.addon-option.selected {
  border-color: var(--purple-600);
  background: var(--blue-50);
}

.addon-option input {
  width: 18px;
  height: 18px;
  accent-color: var(--purple-600);
}

.addon-price {
  color: var(--purple-600);
  font-size: 0.9rem;
}

.summary-box {
  background: var(--blue-50);
  border-radius: 10px;
  padding: 1rem;
}

.summary-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: 1rem;
  border-bottom: 1px solid var(--purple-200);
}

.summary-head strong,
.summary-addon strong {
  color: var(--blue-950);
}

.change-link {
  margin-top: 0.3rem;
  border: 0;
  background: transparent;
  color: var(--grey-500);
  text-decoration: underline;
  cursor: pointer;
  font: inherit;
  padding: 0;
}

.summary-addons {
  display: grid;
  gap: 0.8rem;
  padding-top: 1rem;
}

.summary-addon {
  display: flex;
  justify-content: space-between;
}

.empty-addons {
  margin: 0;
}

.summary-total {
  padding: 0.8rem 1rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.summary-total strong {
  color: var(--purple-600);
  font-size: 1.2rem;
}

.actions {
  display: flex;
  align-items: center;
}

.desktop-actions {
  display: none;
}

.btn-link {
  border: 0;
  background: transparent;
  color: var(--grey-500);
  font: inherit;
  font-weight: 500;
  padding: 0;
  cursor: pointer;
}

.btn-next {
  margin-left: auto;
  border: 0;
  background: var(--blue-950);
  color: var(--white);
  border-radius: 8px;
  padding: 0.8rem 1.25rem;
  font: inherit;
  font-weight: 500;
  cursor: pointer;
}

.btn-next.confirm {
  background: var(--purple-600);
}

.mobile-actions {
  position: fixed;
  left: 0;
  right: 0;
  bottom: 0;
  background: var(--white);
  padding: 1rem;
}

.thank-you {
  min-height: 420px;
  display: grid;
  place-content: center;
  text-align: center;
  gap: 1rem;
}

.thank-you img {
  margin: 0 auto;
}

.thank-you p {
  max-width: 460px;
}

@media (min-width: 900px) {
  .page {
    align-items: center;
    padding: 2rem;
  }

  .card {
    max-width: 940px;
    background: var(--white);
    border-radius: 14px;
    box-shadow: 0 20px 36px rgba(2, 41, 90, 0.15);
    padding: 1rem;
    display: grid;
    grid-template-columns: 274px 1fr;
    gap: 1.5rem;
  }

  .sidebar {
    min-height: 568px;
    border-radius: 10px;
    padding: 2.5rem 2rem;
    background-image: url('../assets/images/bg-sidebar-desktop.svg');
  }

  .steps {
    flex-direction: column;
    align-items: flex-start;
    gap: 1.8rem;
  }

  .step-item {
    gap: 1rem;
  }

  .step-copy {
    display: grid;
    gap: 0.2rem;
    text-transform: uppercase;
  }

  .step-label {
    color: var(--blue-300);
    font-size: 0.75rem;
  }

  .step-title {
    color: var(--white);
    letter-spacing: 0.07em;
    font-size: 0.87rem;
    font-weight: 700;
  }

  .content {
    margin: 0;
    box-shadow: none;
    padding: 2.4rem 4.4rem 1rem 2.5rem;
    display: flex;
    flex-direction: column;
  }

  .form-shell {
    min-height: 100%;
  }

  .panel {
    margin-top: 0.4rem;
  }

  .panel-plans .plans-grid {
    grid-template-columns: repeat(3, 1fr);
  }

  .panel-plans .plan-option {
    align-items: flex-start;
    flex-direction: column;
    gap: 2.5rem;
  }

  .desktop-actions {
    margin-top: auto;
    display: flex;
    width: 100%;
  }

  .mobile-actions {
    display: none;
  }

  .thank-you {
    min-height: 530px;
    padding: 0 3rem;
  }
}
</style>
