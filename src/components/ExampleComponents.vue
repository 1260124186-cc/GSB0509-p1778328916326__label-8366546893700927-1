<script setup lang="ts">
import { ref, reactive, computed } from 'vue'
import { ElMessage, ElMessageBox } from 'element-plus'

// 按钮示例
const handleClick = () => {
  ElMessage.success('按钮点击成功！')
}

// 表格示例数据
interface TableRow {
  id: number
  date: string
  name: string
  address: string
}

const tableData = ref<TableRow[]>([
  { id: 1, date: '2024-01-01', name: '张三', address: '北京市朝阳区xxx街道xxx号' },
  { id: 2, date: '2024-01-02', name: '李四', address: '上海市浦东新区xxx街道xxx号' },
  { id: 3, date: '2024-01-03', name: '王五', address: '广州市天河区xxx街道xxx号' },
  { id: 4, date: '2024-01-04', name: '赵六', address: '深圳市南山区xxx街道xxx号' },
  { id: 5, date: '2024-01-05', name: '钱七', address: '杭州市西湖区xxx街道xxx号' },
  { id: 6, date: '2024-01-06', name: '孙八', address: '南京市鼓楼区xxx街道xxx号' },
  { id: 7, date: '2024-01-07', name: '周九', address: '武汉市武昌区xxx街道xxx号' },
  { id: 8, date: '2024-01-08', name: '吴十', address: '成都市锦江区xxx街道xxx号' },
  { id: 9, date: '2024-01-09', name: '郑十一', address: '西安市雁塔区xxx街道xxx号' },
  { id: 10, date: '2024-01-10', name: '王十二', address: '重庆市渝中区xxx街道xxx号' },
  { id: 11, date: '2024-01-11', name: '李十三', address: '天津市和平区xxx街道xxx号' },
  { id: 12, date: '2024-01-12', name: '张十四', address: '苏州市姑苏区xxx街道xxx号' },
])

// 搜索功能
const searchKeyword = ref('')

const filteredData = computed(() => {
  if (!searchKeyword.value) return tableData.value
  const keyword = searchKeyword.value.toLowerCase()
  return tableData.value.filter(
    (row) =>
      row.name.toLowerCase().includes(keyword) ||
      row.address.toLowerCase().includes(keyword) ||
      row.date.toLowerCase().includes(keyword)
  )
})

// 分页功能
const currentPage = ref(1)
const pageSize = ref(5)

const paginatedData = computed(() => {
  const start = (currentPage.value - 1) * pageSize.value
  const end = start + pageSize.value
  return filteredData.value.slice(start, end)
})

const handleCurrentChange = (page: number) => {
  currentPage.value = page
}

const handleSizeChange = (size: number) => {
  pageSize.value = size
  currentPage.value = 1
}

// 批量删除功能
const selectedRows = ref<TableRow[]>([])

const handleSelectionChange = (selection: TableRow[]) => {
  selectedRows.value = selection
}

const handleBatchDelete = async () => {
  if (selectedRows.value.length === 0) {
    ElMessage.warning('请先选择要删除的数据')
    return
  }
  try {
    await ElMessageBox.confirm(
      `确定要删除选中的 ${selectedRows.value.length} 条数据吗？`,
      '删除确认',
      {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        type: 'warning',
      }
    )
    const selectedIds = selectedRows.value.map((row) => row.id)
    tableData.value = tableData.value.filter((row) => !selectedIds.includes(row.id))
    selectedRows.value = []
    ElMessage.success('批量删除成功')
  } catch {
    // 用户取消删除
  }
}

const handleSingleDelete = async (row: TableRow) => {
  try {
    await ElMessageBox.confirm(`确定要删除「${row.name}」吗？`, '删除确认', {
      confirmButtonText: '确定',
      cancelButtonText: '取消',
      type: 'warning',
    })
    tableData.value = tableData.value.filter((item) => item.id !== row.id)
    ElMessage.success('删除成功')
  } catch {
    // 用户取消删除
  }
}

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
      <div class="table-toolbar">
        <el-input
          v-model="searchKeyword"
          placeholder="请输入搜索关键词（姓名、地址、日期）"
          clearable
          style="width: 300px; margin-right: 10px"
        />
        <el-button type="danger" @click="handleBatchDelete" :disabled="selectedRows.length === 0">
          批量删除 ({{ selectedRows.length }})
        </el-button>
      </div>
      <el-table
        :data="paginatedData"
        stripe
        border
        style="width: 100%; margin-top: 16px"
        @selection-change="handleSelectionChange"
      >
        <el-table-column type="selection" width="55" />
        <el-table-column prop="date" label="日期" width="180" />
        <el-table-column prop="name" label="姓名" width="180" />
        <el-table-column prop="address" label="地址" />
        <el-table-column label="操作" width="180">
          <template #default="{ row }">
            <el-button type="primary" size="small">编辑</el-button>
            <el-button type="danger" size="small" @click="handleSingleDelete(row)">删除</el-button>
          </template>
        </el-table-column>
      </el-table>
      <el-pagination
        style="margin-top: 16px; justify-content: flex-end"
        layout="total, sizes, prev, pager, next, jumper"
        :total="filteredData.length"
        :current-page="currentPage"
        :page-size="pageSize"
        :page-sizes="[5, 10, 20]"
        @current-change="handleCurrentChange"
        @size-change="handleSizeChange"
      />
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

.table-toolbar {
  display: flex;
  align-items: center;
}
</style>
