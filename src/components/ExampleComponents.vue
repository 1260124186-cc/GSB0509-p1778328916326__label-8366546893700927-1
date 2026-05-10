<script setup lang="ts">
import { ref, reactive } from 'vue'
import { ElMessage } from 'element-plus'

// 按钮示例
const handleClick = () => {
  ElMessage.success('按钮点击成功！')
}

// 表格示例数据
interface TableRow {
  date: string
  name: string
  address: string
}

const tableData = ref<TableRow[]>([
  {
    date: '2024-01-01',
    name: '张三',
    address: '北京市朝阳区xxx街道xxx号',
  },
  {
    date: '2024-01-02',
    name: '李四',
    address: '上海市浦东新区xxx街道xxx号',
  },
  {
    date: '2024-01-03',
    name: '王五',
    address: '广州市天河区xxx街道xxx号',
  },
  {
    date: '2024-01-04',
    name: '赵六',
    address: '深圳市南山区xxx街道xxx号',
  },
])

// 表单示例
interface FormData {
  name: string
  region: string
  date: string
  delivery: boolean
  type: string[]
  desc: string
}

const formData = reactive<FormData>({
  name: '',
  region: '',
  date: '',
  delivery: false,
  type: [],
  desc: '',
})

const handleSubmit = () => {
  ElMessage.success('表单提交成功！')
  console.log('表单数据:', formData)
}
</script>

<template>
  <div class="example-components">
    <!-- 按钮示例 -->
    <section class="section">
      <h2>按钮示例</h2>
      <div class="button-group">
        <el-button>默认按钮</el-button>
        <el-button type="primary" @click="handleClick">主要按钮</el-button>
        <el-button type="success">成功按钮</el-button>
        <el-button type="warning">警告按钮</el-button>
        <el-button type="danger">危险按钮</el-button>
        <el-button type="info">信息按钮</el-button>
      </div>
      <div class="button-group" style="margin-top: 16px">
        <el-button type="primary" plain>朴素按钮</el-button>
        <el-button type="primary" round>圆角按钮</el-button>
        <el-button type="primary" circle>
          <el-icon><Search /></el-icon>
        </el-button>
        <el-button type="primary" :loading="false">加载中</el-button>
        <el-button type="primary" disabled>禁用按钮</el-button>
      </div>
    </section>

    <!-- 表格示例 -->
    <section class="section">
      <h2>表格示例</h2>
      <el-table :data="tableData" stripe border style="width: 100%">
        <el-table-column prop="date" label="日期" width="180" />
        <el-table-column prop="name" label="姓名" width="180" />
        <el-table-column prop="address" label="地址" />
        <el-table-column label="操作" width="180">
          <template #default>
            <el-button type="primary" size="small">编辑</el-button>
            <el-button type="danger" size="small">删除</el-button>
          </template>
        </el-table-column>
      </el-table>
    </section>

    <!-- 表单示例 -->
    <section class="section">
      <h2>表单示例</h2>
      <el-form :model="formData" label-width="100px" style="max-width: 600px">
        <el-form-item label="活动名称">
          <el-input v-model="formData.name" placeholder="请输入活动名称" />
        </el-form-item>
        <el-form-item label="活动区域">
          <el-select v-model="formData.region" placeholder="请选择活动区域">
            <el-option label="区域一" value="shanghai" />
            <el-option label="区域二" value="beijing" />
          </el-select>
        </el-form-item>
        <el-form-item label="活动时间">
          <el-date-picker
            v-model="formData.date"
            type="date"
            placeholder="选择日期"
          />
        </el-form-item>
        <el-form-item label="即时配送">
          <el-switch v-model="formData.delivery" />
        </el-form-item>
        <el-form-item label="活动性质">
          <el-checkbox-group v-model="formData.type">
            <el-checkbox value="美食" name="type">美食/餐厅线上活动</el-checkbox>
            <el-checkbox value="地推" name="type">地推活动</el-checkbox>
            <el-checkbox value="线下" name="type">线下主题活动</el-checkbox>
          </el-checkbox-group>
        </el-form-item>
        <el-form-item label="活动形式">
          <el-input
            v-model="formData.desc"
            type="textarea"
            placeholder="请输入活动形式"
          />
        </el-form-item>
        <el-form-item>
          <el-button type="primary" @click="handleSubmit">提交</el-button>
          <el-button>取消</el-button>
        </el-form-item>
      </el-form>
    </section>
  </div>
</template>

<style scoped>
.example-components {
  padding: 20px;
}

.section {
  margin-bottom: 40px;
}

.section h2 {
  margin-bottom: 20px;
  color: #303133;
  font-size: 18px;
  border-bottom: 1px solid #ebeef5;
  padding-bottom: 10px;
}

.button-group {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}
</style>
