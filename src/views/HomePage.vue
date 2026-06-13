<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="primary">
        <ion-title>Crypto Ticker</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding">
      <div class="container-center">
        <ion-button @click="fetchCryptoData" color="primary" class="refresh-btn">
          Refresh
        </ion-button>
      </div>

      <div v-if="isLoading" class="container-center ion-padding">
        <ion-spinner name="crescent"></ion-spinner>
      </div>

      <div v-else>
        <div v-for="coin in cryptoData" :key="coin.id" class="crypto-card">
          <div class="col-rank">
            <span class="label">Rank</span>
            <span class="value-rank">{{ coin.rank }}</span>
          </div>

          <div class="col-info">
            <span class="label-name">{{ coin.name }}</span>
            <span class="value-symbol">{{ coin.symbol }}</span>
          </div>

          <div class="col-price">
            <span class="label">USD</span>
            <span class="value-price">{{ coin.price_usd }}</span>
          </div>
        </div>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup ts>
import { ref, onMounted } from 'vue';
import axios from 'axios';
import { 
  IonPage, IonHeader, IonToolbar, IonTitle, 
  IonContent, IonButton, IonSpinner 
} from '@ionic/vue';

// State Data
const cryptoData = ref([]);
const isLoading = ref(true);

// Fungsi mengambil data dari API CoinLore 
const fetchCryptoData = async () => {
  isLoading.value = true;
  try {
    const response = await axios.get('https://api.coinlore.net/api/tickers/');
    cryptoData.value = response.data.data; // Mengambil array data koin 
  } catch (error) {
    console.error("Gagal mengambil data crypto:", error);
    alert("Terjadi kesalahan saat memuat data.");
  } finally {
    isLoading.value = false;
  }
};

// Ambil data otomatis saat halaman pertama kali dimuat
onMounted(() => {
  fetchCryptoData();
});
</script>

<style scoped>
.container-center {
  display: flex;
  justify-content: center;
  margin-bottom: 15px;
}

.refresh-btn {
  --border-radius: 8px;
  font-weight: 500;
}

/* Desain Kartu List mirip dengan gambar soal */
.crypto-card {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background-color: #FFF8EA; /* Warna krem background */
  border: 1px solid #FAD4AE;
  border-radius: 4px;
  padding: 12px;
  margin-bottom: 8px;
}

.col-rank, .col-price {
  display: flex;
  flex-direction: column;
  align-items: center;
  min-width: 50px;
}

.col-info {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  flex: 1;
  padding-left: 25px;
}

.col-price {
  align-items: flex-end;
}

/* Styling Teks */
.label {
  font-size: 11px;
  color: #888;
}

.label-name {
  font-size: 11px;
  color: #888;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  max-width: 150px;
}

.value-rank {
  font-size: 18px;
  font-weight: bold;
  color: #000;
}

.value-symbol {
  font-size: 20px;
  font-weight: bold;
  color: #000;
}

.value-price {
  font-size: 16px;
  font-weight: bold;
  color: #000;
}
</style>