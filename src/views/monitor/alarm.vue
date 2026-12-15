<template>
  <div class="alarm-page board-page">
    <section class="panel">
      <el-form :model="queryParams" inline class="query-form">
        <el-form-item label="车牌号">
          <el-input v-model="queryParams.plateNumber" clearable style="width: 140px" />
        </el-form-item>
        <el-form-item label="车辆VIN">
          <el-input v-model="queryParams.vin" clearable style="width: 180px" />
        </el-form-item>
        <el-form-item label="运营单位">
          <el-select v-model="queryParams.company" placeholder="全部" clearable style="width: 200px">
            <el-option v-for="item in COMPANIES" :key="item" :label="item" :value="item" />
          </el-select>
        </el-form-item>
        <el-form-item label="车品牌">
          <el-select v-model="queryParams.brand" placeholder="全部" clearable style="width: 140px">
            <el-option v-for="item in VEHICLE_BRANDS" :key="item" :label="item" :value="item" />
          </el-select>
        </el-form-item>
        <el-form-item>
          <el-button type="primary" @click="handleQuery">查询</el-button>
          <el-button @click="handleReset">重置</el-button>
        </el-form-item>
      </el-form>

      <el-table v-loading="loading" :data="alarmList">
        <el-table-column type="index" label="序号" width="70" />
        <el-table-column prop="plateNumber" label="车牌号" width="120" />
        <el-table-column prop="vin" label="车辆VIN" min-width="180" />
        <el-table-column prop="vehicleUnit" label="车辆单位" min-width="160" />
        <el-table-column prop="faultCode" label="故障码" width="100" />
        <el-table-column prop="faultReason" label="故障原因" min-width="180" />
        <el-table-column prop="faultDate" label="故障日期" width="120" />
        <el-table-column prop="faultTime" label="发生时间" width="170" />
        <el-table-column prop="faultCount" label="故障次数" width="100" />
        <el-table-column prop="alarmWay" label="告警方式" width="120" />
        <el-table-column prop="handleStatus" label="处理状态" width="110" />
        <el-table-column label="操作" width="80" fixed="right">
          <template #default="{ row }">
            <button type="button" class="text-btn" @click="showRawMessage(row)">查看</button>
          </template>
        </el-table-column>
      </el-table>
      <div class="pager">
        <el-pagination
          v-model:current-page="pageNum"
          v-model:page-size="pageSize"
          :total="total"
          :page-sizes="[10, 20, 30, 50]"
          layout="total, sizes, prev, pager, next"
          @size-change="loadAlarms"
          @current-change="loadAlarms"
        />
      </div>
    </section>

    <el-dialog v-model="messageVisible" title="告警详情" width="640px">
      <el-descriptions :column="1" border>
        <el-descriptions-item label="发生时间">{{ currentAlarm?.faultTime }}</el-descriptions-item>
        <el-descriptions-item label="车牌号">{{ currentAlarm?.plateNumber }}</el-descriptions-item>
        <el-descriptions-item label="告警方式">{{ currentAlarm?.alarmWay }}</el-descriptions-item>
        <el-descriptions-item label="告警内容">{{ currentAlarm?.content || currentAlarm?.faultReason }}</el-descriptions-item>
      </el-descriptions>
    </el-dialog>
  </div>
</template>

<script setup lang="ts">
defineOptions({ name: "MonitorAlarm" });

import { onMounted, ref } from "vue";
import MonitorAPI from "@/api/monitor";
import { COMPANIES, VEHICLE_BRANDS } from "@/constants/monitor";
import type { AlarmRecord } from "@/types/api/monitor";

const loading = ref(false);
const alarmList = ref<AlarmRecord[]>([]);
const total = ref(0);
const pageNum = ref(1);
const pageSize = ref(10);
const messageVisible = ref(false);
const currentAlarm = ref<AlarmRecord>();

const queryParams = ref({
  plateNumber: "",
  vin: "",
  company: "",
  brand: "",
});

async function loadAlarms() {
  loading.value = true;
  try {
    const data = await MonitorAPI.getAlarms({ ...queryParams.value, pageNum: pageNum.value, pageSize: pageSize.value });
    alarmList.value = data.list;
    total.value = data.total;
  } finally {
    loading.value = false;
  }
}

function handleQuery() {
  pageNum.value = 1;
  loadAlarms();
}

function handleReset() {
  queryParams.value = { plateNumber: "", vin: "", company: "", brand: "" };
  handleQuery();
}

function showRawMessage(row: AlarmRecord) {
  currentAlarm.value = row;
  messageVisible.value = true;
}

onMounted(loadAlarms);
</script>

<style lang="scss" scoped>
.query-form {
  margin-bottom: 8px;
}

.hint {
  margin: 0 0 16px;
  font-size: 13px;
  color: var(--shell-muted, #66758b);
}

.mb-16 {
  margin-bottom: 16px;
}

.pager {
  display: flex;
  justify-content: flex-end;
  margin-top: 16px;
}

.key-mark {
  margin-left: 8px;
  font-size: 12px;
  color: var(--shell-fault, #c2410c);
}

.raw-message {
  padding: 16px;
  margin: 0;
  font-size: 13px;
  line-height: 1.6;
  color: var(--shell-text, #1b2b43);
  word-break: break-all;
  background: var(--shell-bg, #f4f6fa);
  border-radius: 16px;
}

.rule-grid {
  display: grid;
  gap: 8px;
  margin-bottom: 16px;
  font-size: 13px;
  color: var(--shell-muted, #66758b);

  p {
    margin: 0;
  }
}

.frame {
  display: grid;
  grid-template-columns: 1.4fr 1fr;
  gap: 12px;
}

.audit-hint {
  margin-left: 8px;
  font-size: 12px;
  color: var(--shell-muted, #66758b);
}

.level-row {
  display: grid;
  grid-template-columns: 24px 1fr 120px;
  gap: 12px;
  align-items: center;
  margin-bottom: 12px;
  font-size: 13px;
  color: var(--shell-muted, #66758b);
}
</style>
