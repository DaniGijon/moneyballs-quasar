<template>
  <q-page>
    <div class="q-pa-md">
      <q-list
        bordered
        separator
      >

        <q-slide-item
          @right="onEntrySlideRight($event, entry)"
          left-color="positive"
          right-color="negative"
          v-for="entry in entries"
          :key="entry.id"
        >
          <template v-slot:left>
            <q-icon name="done" />
          </template>
          <template v-slot:right>
            <q-icon name="delete" />
          </template>

            <q-item>
              <q-item-section
              class="text-weight-bold"
                :class="useAmountColorClass(entry.amount)"
              >
                {{entry.name}}
              </q-item-section>
              <q-item-section
              class="text-weight-bold"
              :class="useAmountColorClass(entry.amount)"
              side>
                {{useCurrencify(entry.amount)}}
              </q-item-section>
            </q-item>
        </q-slide-item>
      </q-list>
    </div>

    <q-footer class="bg-transparent">
      <div class="row q-mb-sm q-px-md q-py-sm shadow-up-3">
        <div class="col text-grey-7 text-h6">Balance: </div>
        <div
        :class="useAmountColorClass(balance)"
        class="col text-h6 text-right"> {{ useCurrencify(balance) }}</div>
      </div>
      <q-form @submit="addEntry" class="row q-px-sm q-pb-sm q-col-gutter-sm bg-primary">
        <div class="col">
          <q-input v-model="addEntryForm.name" ref="nameRef"  outlined placeholder="Name" bg-color="white" dense/>
        </div>
        <div class="col">
          <q-input  v-model.number="addEntryForm.amount" outlined placeholder="Amount" bg-color="white" dense input-class="text-right" type="number" step="0.01"/>
        </div>
        <div class="col col-auto">
          <q-btn color="primary" icon="add" type="submit" round></q-btn>
        </div>
      </q-form>
    </q-footer>
  </q-page>
</template>

<script setup>

/*
imports
*/

import {ref, computed, reactive} from 'vue'
import { uid, useQuasar } from 'quasar'
import {useCurrencify} from 'src/use/useCurrencify'
import { useAmountColorClass } from 'src/use/useAmountColorClass'


/*
  quasar
*/

const $q = useQuasar()

/*
entries
*/

const entries = ref([
  {
    id: 'id1',
    name: 'Salary',
    amount: 4999.99
  },
  {
    id: 'id2',
    name: 'Rent',
    amount: -999
  },
  {
    id: 'id3',
    name: 'Phone',
    amount: -14.99
  },
  {
    id: 'id4',
    name: 'Unknown',
    amount: 0
  }
])

/*
  balance
*/

const balance = computed (() => {
  return entries.value.reduce((accumulator, {amount }) => {
    return accumulator + amount
  }, 0)
})

/*
  add entry
*/

const nameRef = ref(null)

const addEntryForm = reactive({
  name: '',
  amount: null
})

const addEntryFormReset = () => {
  addEntryForm.name = ''
  addEntryForm.amount = null

  nameRef.value.focus()
}

const addEntry = () => {
  const newEntry = Object.assign({}, addEntryForm, {id: uid() })
  entries.value.push(newEntry)
  addEntryFormReset()
}

/*
  slide items
*/
const onEntrySlideRight = ( {reset} , entry) => {
  $q.dialog({
        title: 'Delete Entry',
        message: `
        Delete this entry?
        <div class="text-weight-bold ${ useAmountColorClass(entry.amount) }">
          ${ entry.name } : ${ useCurrencify(entry.amount) }
        </div>
        `,
        cancel: true,
        persistent: true,
        html:true,
        ok: {
          label: 'Delete',
          color: 'negative',
          noCaps: true
        },
        cancel: {
          label: 'Cancel',
          color: 'primary',
          noCaps: true
        },

      }).onOk(() => {
         deleteEntry(entry.id)
      }).onCancel(() => {
         reset()
      })
}

/*
  delete entry
*/
const deleteEntry = entryId => {
  const index = entries.value.findIndex(entry => entry.id === entryId)
  entries.value.splice(index, 1)
  $q.notify({
    message : 'Entry deleted',
    position: 'top'
  })
}

</script>
