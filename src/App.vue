<script setup>
import { ref, computed, watch } from 'vue'

const STORAGE_KEY = 'internship_tracker_logs_v1'

const systemName = ref('ระบบติดตามการฝึกงานและฝึกอาชีพ')
const traineeName = ref('สมชาย ใจดี')
const workplace = ref('บริษัท เทคโนโลยีจำกัด')
const targetHours = ref(160)

const defaultLogs = [
  {
    id: 1,
    date: '2026-12-10',
    activity: 'ตรวจสอบระบบเครือข่ายและบันทึกข้อมูลอุปกรณ์',
    skill: 'Network & IT Support',
    hours: 8,
    status: 'อนุมัติแล้ว'
  },
  {
    id: 2,
    date: '2026-12-11',
    activity: 'ช่วยเตรียมเอกสารฝึกอบรมและทดสอบระบบเบื้องต้น',
    skill: 'QA & Documentation',
    hours: 4,
    status: 'รอตรวจสอบ'
  }
]

function loadLogs() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY)
    if (!raw) return defaultLogs
    const parsed = JSON.parse(raw)
    return Array.isArray(parsed) ? parsed : defaultLogs
  } catch {
    return defaultLogs
  }
}

const logs = ref(loadLogs())

watch(
  logs,
  (val) => {
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(val))
    } catch {
      // ข้ามหากเบราว์เซอร์บล็อกพื้นที่จัดเก็บ
    }
  },
  { deep: true }
)

const newDate = ref('2026-12-11')
const newActivity = ref('')
const newSkill = ref('')
const newHours = ref(8)
const filterStatus = ref('ทั้งหมด')

const approvedHours = computed(() =>
  logs.value
    .filter((item) => item.status === 'อนุมัติแล้ว')
    .reduce((sum, item) => sum + Number(item.hours || 0), 0)
)

const totalHours = computed(() =>
  logs.value.reduce((sum, item) => sum + Number(item.hours || 0), 0)
)

const progressPercent = computed(() => {
  if (!targetHours.value || targetHours.value <= 0) return 0
  return Math.min(100, Math.round((approvedHours.value / targetHours.value) * 100))
})

const filteredLogs = computed(() => {
  if (filterStatus.value === 'ทั้งหมด') return logs.value
  return logs.value.filter((item) => item.status === filterStatus.value)
})

function addLog() {
  if (!newDate.value || !newActivity.value.trim()) return

  logs.value.unshift({
    id: Date.now(),
    date: newDate.value,
    activity: newActivity.value.trim(),
    skill: newSkill.value.trim() || 'ทักษะทั่วไป',
    hours: Number(newHours.value) || 1,
    status: 'รอตรวจสอบ'
  })

  newActivity.value = ''
  newSkill.value = ''
  newHours.value = 8
}

function toggleApprove(id) {
  const target = logs.value.find((item) => item.id === id)
  if (!target) return
  target.status = target.status === 'อนุมัติแล้ว' ? 'รอตรวจสอบ' : 'อนุมัติแล้ว'
}

function removeLog(id) {
  logs.value = logs.value.filter((item) => item.id !== id)
}

function resetSampleData() {
  logs.value = [...defaultLogs]
  localStorage.setItem(STORAGE_KEY, JSON.stringify(logs.value))
}

function exportCsv() {
  const headers = ['วันที่', 'กิจกรรม', 'ทักษะ', 'ชั่วโมง', 'สถานะ']
  const rows = filteredLogs.value.map((item) => [
    item.date,
    item.activity,
    item.skill,
    item.hours,
    item.status
  ])

  const escapeCell = (val) => `"${String(val ?? '').replace(/"/g, '""')}"`
  const csvContent = [headers, ...rows]
    .map((row) => row.map(escapeCell).join(','))
    .join('\r\n')

  // เพิ่ม BOM (\uFEFF) เพื่อให้เปิดไฟล์ภาษาไทยใน Excel ได้ไม่เพี้ยน
  const blob = new Blob(['\uFEFF' + csvContent], {
    type: 'text/csv;charset=utf-8;'
  })
  const url = URL.createObjectURL(blob)
  const link = document.createElement('a')
  link.href = url
  link.download = `internship-logs-${new Date().toISOString().slice(0, 10)}.csv`
  document.body.appendChild(link)
  link.click()
  document.body.removeChild(link)
  URL.revokeObjectURL(url)
}
</script>

<template>
  <div class="page">
    <header class="hero">
      <div class="hero-info">
        <h1>{{ systemName }}</h1>
        <p class="place">
          ผู้ฝึก: <strong>{{ traineeName }}</strong> | สถานประกอบการ: <strong>{{ workplace }}</strong>
        </p>
      </div>

      <div class="stat-panel">
        <div class="stat-top">
          <span>ชั่วโมงที่อนุมัติแล้ว</span>
          <strong>{{ approvedHours }} / {{ targetHours }} ชม.</strong>
        </div>
        <div class="progress-track">
          <div class="progress-fill" :style="{ width: progressPercent + '%' }"></div>
        </div>
        <div class="stat-foot">
          <span>ความคืบหน้า: <strong>{{ progressPercent }}%</strong></span>
          <span>รวมที่บันทึก: <strong>{{ totalHours }}</strong> ชม.</span>
        </div>
      </div>
    </header>

    <section class="card">
      <div class="card-head">
        <h2>บันทึกกิจกรรมประจำวัน</h2>
        <span class="hint">บันทึกอัตโนมัติลงเบราว์เซอร์ (localStorage)</span>
      </div>

      <form @submit.prevent="addLog" class="form-grid">
        <input v-model="newDate" type="date" class="input" required />
        <input
          v-model="newActivity"
          type="text"
          class="input"
          placeholder="รายละเอียดงานหรือสิ่งที่ฝึกทำ"
          required
        />
        <input
          v-model="newSkill"
          type="text"
          class="input"
          placeholder="ทักษะที่ได้รับ (เช่น Vue, Excel, ช่างไฟ)"
        />
        <input
          v-model.number="newHours"
          type="number"
          class="input"
          min="1"
          max="24"
          required
        />
        <button type="submit" class="btn btn-primary">เพิ่มบันทึก</button>
      </form>
    </section>

    <section class="card">
      <div class="toolbar">
        <div>
          <h2>รายการบันทึกการฝึกงาน</h2>
          <span class="hint">แสดง {{ filteredLogs.length }} รายการ</span>
        </div>

        <div class="toolbar-actions">
          <select v-model="filterStatus" class="input select">
            <option value="ทั้งหมด">แสดงทั้งหมด</option>
            <option value="อนุมัติแล้ว">เฉพาะที่อนุมัติแล้ว</option>
            <option value="รอตรวจสอบ">เฉพาะที่รอตรวจสอบ</option>
          </select>
          <button type="button" @click="exportCsv" class="btn btn-success">
            ส่งออก CSV
          </button>
          <button type="button" @click="resetSampleData" class="btn btn-outline">
            รีเซ็ตข้อมูลตัวอย่าง
          </button>
        </div>
      </div>

      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>วันที่</th>
              <th>กิจกรรม</th>
              <th>ทักษะ</th>
              <th class="num">ชั่วโมง</th>
              <th>สถานะ</th>
              <th>จัดการ</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="log in filteredLogs" :key="log.id">
              <td class="nowrap">{{ log.date }}</td>
              <td class="activity-col">{{ log.activity }}</td>
              <td><span class="skill-chip">{{ log.skill }}</span></td>
              <td class="num"><strong>{{ log.hours }}</strong></td>
              <td class="nowrap">
                <span :class="['badge', log.status === 'อนุมัติแล้ว' ? 'ok' : 'wait']">
                  {{ log.status }}
                </span>
              </td>
              <td class="actions nowrap">
                <button @click="toggleApprove(log.id)" class="btn btn-outline">
                  {{ log.status === 'อนุมัติแล้ว' ? 'ยกเลิกอนุมัติ' : 'อนุมัติ' }}
                </button>
                <button @click="removeLog(log.id)" class="btn btn-delete">ลบ</button>
              </td>
            </tr>
            <tr v-if="filteredLogs.length === 0">
              <td colspan="6" class="empty">ไม่มีรายการในสถานะที่เลือก</td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>
  </div>
</template>

<style scoped>
.page {
  max-width: 1040px;
  margin: 0 auto;
  padding: 28px 18px 48px;
  color: #0f172a;
}
.hero {
  display: grid;
  grid-template-columns: 1.35fr 1fr;
  gap: 20px;
  align-items: center;
  background: linear-gradient(135deg, #1d4ed8 0%, #0f172a 100%);
  color: #ffffff;
  padding: 24px;
  border-radius: 16px;
  margin-bottom: 20px;
  box-shadow: 0 10px 25px -10px rgba(15, 23, 42, 0.35);
}
@media (max-width: 820px) {
  .hero {
    grid-template-columns: 1fr;
  }
}
.tag {
  display: inline-block;
  background: rgba(255, 255, 255, 0.16);
  color: #e0f2fe;
  padding: 4px 12px;
  border-radius: 999px;
  font-size: 12px;
  font-weight: 600;
  margin-bottom: 10px;
}
.hero h1 {
  margin: 0 0 8px;
  font-size: 26px;
  line-height: 1.3;
  color: #ffffff;
}
.place {
  margin: 0;
  color: #dbeafe;
  font-size: 14.5px;
}
.stat-panel {
  background: #ffffff;
  color: #0f172a;
  padding: 16px 18px;
  border-radius: 12px;
}
.stat-top, .stat-foot {
  display: flex;
  justify-content: space-between;
  font-size: 14px;
  color: #334155;
}
.stat-top strong, .stat-foot strong {
  color: #0f172a;
}
.progress-track {
  height: 10px;
  background: #e2e8f0;
  border-radius: 999px;
  overflow: hidden;
  margin: 10px 0;
}
.progress-fill {
  height: 100%;
  background: #16a34a;
  border-radius: 999px;
  transition: width 0.25s ease;
}
.card {
  background: #ffffff;
  border: 1px solid #cbd5e1;
  border-radius: 16px;
  padding: 22px;
  margin-bottom: 20px;
  box-shadow: 0 4px 14px -8px rgba(15, 23, 42, 0.12);
}
.card-head, .toolbar {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  margin-bottom: 16px;
}
.toolbar-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  align-items: center;
}
h2 {
  margin: 0;
  font-size: 19px;
  color: #0f172a;
}
.hint {
  font-size: 13px;
  color: #475569;
}
.form-grid {
  display: grid;
  grid-template-columns: 165px 1.4fr 1fr 95px auto;
  gap: 10px;
}
@media (max-width: 900px) {
  .form-grid {
    grid-template-columns: 1fr;
  }
}
.input {
  width: 100%;
  padding: 10px 12px;
  border-radius: 10px;
  border: 1px solid #94a3b8;
  background: #ffffff;
  color: #0f172a;
  font-size: 14px;
}
.input::placeholder {
  color: #64748b;
}
.input:focus {
  outline: none;
  border-color: #2563eb;
  box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.15);
}
.select {
  width: auto;
  min-width: 185px;
  font-weight: 600;
}
.btn {
  padding: 10px 14px;
  border-radius: 10px;
  border: 1px solid transparent;
  font-size: 13.5px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.15s ease, transform 0.05s ease;
}
.btn:active {
  transform: scale(0.99);
}
.btn-primary {
  background: #2563eb;
  color: #ffffff;
}
.btn-primary:hover {
  background: #1d4ed8;
}
.btn-success {
  background: #15803d;
  color: #ffffff;
}
.btn-success:hover {
  background: #166534;
}
.btn-outline {
  background: #ffffff;
  color: #0f172a;
  border-color: #cbd5e1;
}
.btn-outline:hover {
  background: #f8fafc;
}
.btn-delete {
  background: #fee2e2;
  color: #991b1b;
  border-color: #fca5a5;
}
.btn-delete:hover {
  background: #fecaca;
}
.table-wrap {
  overflow-x: auto;
}
table {
  width: 100%;
  border-collapse: collapse;
}
th {
  background: #f8fafc;
  color: #1e293b;
  font-weight: 700;
  font-size: 13.5px;
  text-align: left;
  padding: 12px;
  border-bottom: 2px solid #e2e8f0;
}
td {
  padding: 12px;
  border-bottom: 1px solid #e2e8f0;
  color: #0f172a;
  font-size: 14px;
  vertical-align: middle;
}
tbody tr:hover {
  background: #f8fafc;
}
.activity-col {
  min-width: 220px;
  color: #0f172a;
}
.num {
  text-align: center;
}
.nowrap {
  white-space: nowrap;
}
.skill-chip {
  display: inline-block;
  background: #e0f2fe;
  color: #075985;
  padding: 4px 10px;
  border-radius: 8px;
  font-size: 12.5px;
  font-weight: 600;
}
.badge {
  display: inline-block;
  padding: 4px 10px;
  border-radius: 999px;
  font-size: 12px;
  font-weight: 700;
}
.badge.ok {
  background: #dcfce7;
  color: #14532d;
}
.badge.wait {
  background: #fef3c7;
  color: #78350f;
}
.actions {
  display: flex;
  gap: 8px;
}
.empty {
  text-align: center;
  color: #475569;
  padding: 24px;
}
</style>
