<template>
  <div class="p-6 bg-gray-100 min-h-screen">
    <!-- Top Bar -->
    <div
      class="bg-white shadow rounded-xl p-4 flex justify-between items-center mb-6"
    >
      <h1 class="text-xl font-semibold text-blue-700">Riwayat Pemesanan</h1>

      <div class="flex gap-3">
        <div class="bg-blue-50 px-4 py-2 rounded-lg text-blue-700 font-medium">
          Total Riwayat: {{ list.length }}
        </div>
      </div>
    </div>

    <!-- Tabel -->
    <div class="bg-white shadow rounded-xl">
      <table class="w-full table-auto">
        <thead class="bg-gray-50">
          <tr class="text-left text-gray-700">
            <th class="p-4 font-semibold">Nama Tujuan</th>
            <th class="p-4 font-semibold">Jadwal Keberangkatan</th>
            <th class="p-4 font-semibold">Status Pembayaran</th>
            <th class="p-4"></th>
          </tr>
        </thead>

        <tbody>
          <tr
            v-for="(item, i) in list"
            :key="i"
            class="border-b hover:bg-gray-50"
          >
            <td class="p-4 font-medium">{{ item.tujuan }}</td>
            <td class="p-4">{{ item.jadwal }}</td>
            <td class="p-4">
              <span
                class="px-3 py-1 rounded-full text-sm font-semibold"
                :class="{
                  'bg-green-100 text-green-700': item.status === 'Lunas',
                  'bg-yellow-100 text-yellow-700': item.status === 'Menunggu',
                  'bg-red-100 text-red-700': item.status === 'Belum Bayar',
                }"
              >
                {{ item.status }}
              </span>
            </td>
            <td class="p-4 text-right">
              <button
                class="text-blue-500 hover:underline"
                @click="goToInvoice"
              >
                Lihat Detail
              </button>
            </td>
         
          </tr>
        </tbody>
      </table>
    </div>

    <!-- Bottom Button -->
    <div class="mt-6 flex justify-end gap-4">
      <button class="px-4 py-2 bg-gray-200 rounded-lg hover:bg-gray-300">
        Kembali
      </button>
      <button
        class="px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700"
      >
        Pembayaran
      </button>
    </div>
  </div>
</template>

<script setup>
import { useRouter } from "vue-router"

const router = useRouter();

const list = [
  {
    tujuan: "Jakarta → Bandung",
    jadwal: "12 Desember 2025 • 08:00 WIB",
    status: "Lunas",
  },
  {
    tujuan: "Solo → Surabaya",
    jadwal: "15 Desember 2025 • 10:30 WIB",
    status: "Menunggu",
  },
  {
    tujuan: "Yogyakarta → Bali",
    jadwal: "20 Desember 2025 • 07:45 WIB",
    status: "Belum Bayar",
  },
];

const goToInvoice = () => {
  router.push("/invoice");
};
</script>
