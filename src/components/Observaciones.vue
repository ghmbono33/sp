<template>
  <div style="margin-top: 25px"></div>

  <div class="componente-inline">
    <!-- <a-form-item label="Estado" v-if="st.dt.tipoSolicitud === '2' || st.dt.tipoSolicitud === '3'">
      <a-select v-model:value="st.dt.estado" style="width: 230px" disabled>
        <a-select-option value="1"
          >Pdte Aprobación Dr {{ st.dt.tipoSolicitud === '2' ? 'Compras' : 'Negocio' }}</a-select-option
        >
        <a-select-option value="2">Aprobada</a-select-option>
        <a-select-option value="3" disabled>Rechazada</a-select-option>
      </a-select>
    </a-form-item> -->
    <a-form-item label="Estado" v-if="(st.dt.tipoSolicitud === '2' || st.dt.tipoSolicitud === '3') && st.dt.id !== '0'">
      <!-- {{  textoEstado }} -->
      <a-input disabled v-model:value="textoEstado" style="width: 230px" />
    </a-form-item>

    <a-form-item name="fec_pago" label="Fecha Pago" :rules="[{ required: true, message: 'Campo obligatorio' }]">
      <!-- no permite seleccionar una fecha anterior a hoy -->
      <a-input
        type="date"
        style="width: 130px"
        v-model:value="st.dt.fec_pago"
        :min="new Date().toISOString().split('T')[0]"
      />
    </a-form-item>

    <a-form-item name="justif_pago" label="Requiere Justificante de Pago" style="margin-left: 20px">
      <a-checkbox v-model:checked="st.dt.justif_pago" />
    </a-form-item>
    <template v-if="st.dt.justif_pago">
      <a-form-item
        name="justif_destinat"
        label="Destinatario "
        style="margin-left: 10px"
        :rules="[{ required: st.dt.justif_pago, message: 'Campo obligatorio' }]"
      >
        <a-input v-model:value="st.dt.justif_destinat" style="width: 400px" maxlength="120" />
      </a-form-item>
      <a-form-item
        name="justif_motivo"
        label="Motivo:"
        style="margin-left: 10px"
        :rules="[{ required: st.dt.justif_pago, message: 'Campo obligatorio' }]"
      >
        <a-input v-model:value="st.dt.justif_motivo" style="width: 400px" maxlength="120" />
      </a-form-item>
    </template>
  </div>
  <div>
    <a-form-item
      v-if="st.dt.id !== '0' && st.dt.tipoSolicitud !== '4'"
      name="doc_contabilizado"
      label="Documento Contabilizado"
      style="margin-left: 20px"
    >
      <a-input disabled v-model:value="st.dt.doc_contabilizado" style="width: 130px" />
    </a-form-item>
  </div>

  <div>
    <a-form-item name="observa" :rules="[{ required: st.dt.tipoSolicitud === '4' }]" label="Observaciones">
      <a-textarea v-model:value="st.dt.observa" :rows="3" :maxlength="800" style="width: 1100px; resize: none" />
    </a-form-item>
    <div style="display: block !important"></div>
  </div>
</template>

<script setup>
import { computed } from 'vue';
import { useStore } from '../stores/store.js';
const st = useStore();

const textoEstado = computed(() => {
  if ((st.dt.tipoSolicitud === '2' || st.dt.tipoSolicitud === '3') && st.dt.id !== '0') {
    switch (st.dt.estado) {
      case '1':
        return st.dt.tipoSolicitud === '2' ? 'Pdte Aprobación Dr Compras' : 'Pdte Aprobación Dr Negocio';
      case '2':
        return 'Aprobada';
      case '3':
        return 'Rechazada';
      default:
        return '';
    }
  }
  return '';
});
</script>

<style lang="scss" scoped></style>
