<template>
  <!-- <a-layout>
    <a-layout-header>
      <a-menu v-model:selectedKeys="selectedKeys" theme="dark" mode="horizontal" :style="{ lineHeight: '64px' }">
        <RouterLink to="/">
          <a-menu-item key="home"> Crear </a-menu-item>
        </RouterLink>
        <RouterLink to="/list">
          <a-menu-item key="list"> Listado </a-menu-item>
        </RouterLink>
        <RouterLink to="/pruebas">
          <a-menu-item key="pruebas"> Pruebas </a-menu-item>
        </RouterLink>
      </a-menu>
    </a-layout-header>
    <a-layout-content class="contenedor">
      <RouterView />
    </a-layout-content>
  </a-layout> -->
  <header>Solicitud de Pago.</header>

  <a-modal
    v-model:visible="sinAcceso"
    title="Solicitud de Pago"
    :footer="null"
    :closable="false"
    :maskClosable="false"
    :keyboard="false"
  >
    <h3 style="color: red">No tiene acceso a la aplicación</h3>
  </a-modal>
  <div class="contenedor">
    <RouterView />
  </div>
</template>

<!-- ...................................................... -->
<script setup>
import { RouterView } from 'vue-router';
import { useStore } from './stores/store';
import { httpJSONP } from './helpers/http';
import { ref } from 'vue';
import { urlParam } from './helpers/varios';

// Rutas & Store
const st = useStore();

//Control de acceso, se utilizará solo en la fase de pruebas, luego podrá entrar todo el mundo
const sinAcceso = ref(false);

const inicio = async () => {
  //Es la  primera función que se ejecuta al cargar la aplicación
  await accesos();

  //Obtenemos T=TODAS las sociedades
  const socsTodas = await httpJSONP('Busquedas_jsonp.asp', { empresas: 'T' });
  st.gb.optSociedades = socsTodas.map((soc) => ({ label: soc.nomsociedad, value: soc.sociedad }));

  //Obtenemos U=Solo sociedades UTE
  const socsUTE = await httpJSONP('Busquedas_jsonp.asp', { empresas: 'U' });
  st.gb.optSociedadesUTE = socsUTE.map((soc) => ({ label: soc.nomsociedad, value: soc.sociedad }));

  //Obtenemos N=Solo sociedades no UTE
  const socsNoUTE = await httpJSONP('Busquedas_jsonp.asp', { empresas: 'N' });
  st.gb.optSociedadesNoUTE = socsNoUTE.map((soc) => ({ label: soc.nomsociedad, value: soc.sociedad }));

  //Obtenemos las vías de pago
  const vias = await httpJSONP('Busquedas_jsonp.asp', { viasPago: 'X' });

  //Ejemplo  ({vias:'G#P-Confirming Pronto Pago||I#P-Confirming Transferencia||O#P-Transferencias Electrónica'});
  //Que al pasarlo a st.gb.viasPago será:
  // [{label:"P-Confirming Pronto Pago", value:"G"}, ...]
  // de forma que  el array está ordenado por LABEL
  st.gb.viasPago = vias.vias
    .split('||')
    .map((item) => {
      const [value, label] = item.split('#');
      return { label: label.trim(), value: value.trim() };
    })
    .sort((a, b) => a.label.localeCompare(b.label));
};

const accesos = async () => {
  const numcontrol = urlParam('numcontrol'); //útil solo si yo emulo a otros usuarios
  const payload = { acceso: numcontrol ? numcontrol : 'X' };
  const response = await httpJSONP('busquedas_jsonp.asp', payload);
  debugger;
  sinAcceso.value = !response[0].acceso;
  st.gb.numcontrol = response[0].numcontrol; //usuario logueado
  st.gb.login = response[0].login; //login empleado logueado
};

inicio();

//NOTA: Tanto selectedKeys como el route y watch que se muestran a continuación comentado se pueden utilizar junto
//al a-layout que hay arriba cuando necesitemos un menú con varias opciones. No lo he borrado para que me sirva
//de ejemplo de futuros proyectos.

// import { ref, watch } from 'vue';
// import { RouterView, useRoute } from 'vue-router';

//selectedKdeys se utiliza en el menú y se actualiza en el watch
// const selectedKeys = ref([]);
// const route = useRoute();

// Con watch observamos el valor de  route.name que cambia según la opción del menú seleccionada
// Al cambiar se actualiza el ref selectedKeys
// watch(
//   () => route.name,
//   () => {
//     selectedKeys.value = [route.name]; //va [] porque es un array
//   }
// );
</script>

<style>
header {
  background-color: var(--naranja);
  color: white;
  width: 100%;
  padding: 0.3rem 10rem;
  margin-bottom: 1rem;
  font-size: 1.5rem;
  font-weight: bold;
}
.contenedor {
  width: 100%;
  padding: 15px 30px;
}
</style>
