<template>
  <div class="workflow-container">
    <!-- 顶部工具栏 -->
    <header class="toolbar">
      <div class="toolbar-left">
        <el-button type="primary" plain class="back-btn" @click="goBackHome">
          🏠 返回首页
        </el-button>
        <div class="logo-circle">WF</div>
        <h3>工作流设计器</h3>
      </div>

      <!-- 中间按钮区域：美化后的下拉菜单 -->
      <div class="toolbar-center">
        <el-dropdown class="custom-dropdown" @command="handleAddAgentNode" trigger="click">
          <!-- 自定义触发按钮 -->
          <div class="fancy-trigger-btn">
            <div class="icon-box">🤖</div>
            <span class="trigger-text">添加智能体节点</span>
            <el-icon class="trigger-arrow"><arrow-down /></el-icon>
          </div>

          <template #dropdown>
            <el-dropdown-menu class="custom-dropdown-menu">
              <!-- 增加一个简单的标题头，提升体验 -->
              <div class="dropdown-header">可选智能体列表</div>

              <el-dropdown-item
                v-for="agent in agents"
                :key="agent.id"
                :command="agent"
                class="styled-dropdown-item"
              >
                <div class="dropdown-item-content">
                  <div class="agent-info-simple">
                    <span class="agent-name-small">{{ agent.name }}</span>
                  </div>
                  <span class="add-icon-hint">+</span>
                </div>
              </el-dropdown-item>

              <!-- 空状态处理 -->
              <div v-if="agents.length === 0" class="empty-dropdown">
                暂无可用智能体
              </div>
            </el-dropdown-menu>
          </template>
        </el-dropdown>
          <!-- 控制节点下拉菜单 -->
          <el-dropdown class="custom-dropdown" @command="handleAddControlNode" trigger="click" style="margin-left: 16px;">
            <div class="fancy-trigger-btn">
              <div class="icon-box">🕹️</div>
              <span class="trigger-text">添加控制节点</span>
              <el-icon class="trigger-arrow"><arrow-down /></el-icon>
            </div>
            <template #dropdown>
              <el-dropdown-menu class="custom-dropdown-menu">
                <div class="dropdown-header">可选控制节点</div>
                <el-dropdown-item
                  v-for="control in controlNodes"
                  :key="control.type"
                  :command="control"
                  class="styled-dropdown-item"
                >
                  <div class="dropdown-item-content">
                    <div class="agent-info-simple">
                      <span class="agent-name-small">{{ control.label }}</span>
                    </div>
                    <span class="add-icon-hint">+</span>
                  </div>
                </el-dropdown-item>
              </el-dropdown-menu>
            </template>
          </el-dropdown>
      </div>

      <div class="toolbar-right">
        <el-button type="success" class="save-btn" @click="handleSave" :loading="saving">
          💾 保存画布
        </el-button>
        <el-button type="primary" class="run-btn" @click="handleRun">
          ▶️ 运行
        </el-button>
      </div>
    </header>

    <!-- 画布区域 (保持不变) -->
    <div class="canvas-wrapper">
      <VueFlow
        v-model="elements"
        :default-viewport="{ zoom: 1 }"
        :min-zoom="0.2"
        :max-zoom="4"
        fit-view-on-init
        @pane-ready="onPaneReady"
        @connect="onConnect"
        @node-double-click="onNodeDoubleClick"
      >
        <Background pattern-color="#aaa" :gap="16" />
        <MiniMap />
        <Controls />

        <template #node-custom="{ id, data, selected }">
          <div class="custom-node-shell" :class="[data.type, { selected }]">
            <div
              v-if="selected"
              class="delete-handle"
              @click.stop="removeNode(id)"
              title="删除节点"
            >×</div>
            <Handle type="target" position="left" class="port-handle" />
            <div class="node-content">
              <template v-if="data.type === 'agent'">
                <div style="position:relative;display:inline-block;">
                  <img
                    :src="data.avatar || 'https://via.placeholder.com/100'"
                    :alt="data.label"
                    class="agent-avatar"
                  />
                  <span v-if="data.loading" class="node-loading-spinner"></span>
                </div>
              </template>
              <template v-else>
                <div class="node-icon" style="position:relative;display:inline-block;">
                  {{ getNodeIcon(data.type) }}
                  <span v-if="data.loading" class="node-loading-spinner"></span>
                </div>
              </template>
              <div class="node-label">{{ data.label }}</div>
            </div>
            <Handle type="source" position="right" class="port-handle" />
          </div>
        </template>
      </VueFlow>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'

// --- 1. 核心库引入 ---
import {
  VueFlow,
  useVueFlow,
  Handle,
} from '@vue-flow/core'

// --- 2. 插件组件引入 ---
import { Background } from '@vue-flow/background'
import { MiniMap } from '@vue-flow/minimap'
import { Controls } from '@vue-flow/controls'

// --- 3. 样式文件引入 ---
import '@vue-flow/core/dist/style.css'
import '@vue-flow/core/dist/theme-default.css'
import '@vue-flow/controls/dist/style.css'
import '@vue-flow/minimap/dist/style.css'

import { ElMessage, ElMessageBox, ElDropdown, ElDropdownMenu, ElDropdownItem } from 'element-plus'
import { ArrowDown } from '@element-plus/icons-vue'

import { getWorkflowData, saveWorkflowData } from '@/utils/workflow'
import api from '../utils/api.js'

// --- 状态定义 ---
const router = useRouter()
const {
  addEdges,
  addNodes,
  removeNodes,
  findNode,
  toObject,
  project,
  viewport
} = useVueFlow()

const elements = ref([])
const saving = ref(false)
const flowInstance = ref(null)
const agents = ref([])
const user = ref(null)

// 控制节点类型列表
const controlNodes = ref([
  { type: 'start', label: '开始', icon: '🚀' },
  { type: 'end', label: '结束', icon: '🏁' },
])

// --- 生命周期 ---
onMounted(() => {
  getUserInfo()
  loadAgents()
  loadData()
})

// --- 业务逻辑 ---
const getUserInfo = () => {
  user.value = api.auth.getCurrentUser()
}

const loadAgents = async () => {
  try {
    if (!user.value) {
      user.value = await api.getUserInfo()
    }
    const response = await api.agent.getUserAgentList(user.value.id)
    agents.value = response.agents || []
  } catch (error) {
    console.error('获取智能体列表失败:', error)
    ElMessage.error('获取智能体列表失败')
    agents.value = []
  }
}

const loadData = async () => {
  try {
    const res = await getWorkflowData()
    if (res && (res.nodes || res.edges)) {
      elements.value = [...(res.nodes || []), ...(res.edges || [])]
    } else {
      elements.value = []
    }
  } catch (error) {
    // ElMessage.error('加载工作流失败')
  }
}

const handleSave = async () => {
  saving.value = true
  try {
    const flowData = toObject()
    await saveWorkflowData(flowData)
    ElMessage.success('保存成功')
  } catch (error) {
    // 显示详细错误信息
    let msg = '保存失败';
    if (error && (error.message || typeof error === 'string')) {
      msg += `: ${error.message || error}`;
    }
    // ElMessage.error(msg)
  } finally {
    saving.value = false
  }
}

const goBackHome = () => {
  router.push('/home')
}

const handleAddAgentNode = (agent) => {
  const id = `node_${Date.now()}_${agent.id}`
  const { x, y, zoom } = viewport.value || { x: 0, y: 0, zoom: 1 }
  const centerX = window.innerWidth / 2
  const centerY = window.innerHeight / 2
  const projected = project({ x: centerX, y: centerY })

  const newNode = {
    id,
    type: 'custom',
    position: {
      x: projected.x + Math.random() * 50 - 25,
      y: projected.y + Math.random() * 50 - 25
    },
    data: {
      label: agent.name,
      type: 'agent',
      agentId: agent.id,
      avatar: agent.avatar
    },
  }

  addNodes([newNode])
}

// 控制节点添加逻辑
const handleAddControlNode = (control) => {
  const id = `node_${Date.now()}_${control.type}`
  const { x, y, zoom } = viewport.value || { x: 0, y: 0, zoom: 1 }
  const centerX = window.innerWidth / 2
  const centerY = window.innerHeight / 2
  const projected = project({ x: centerX, y: centerY })

  const newNode = {
    id,
    type: 'custom',
    position: {
      x: projected.x + Math.random() * 50 - 25,
      y: projected.y + Math.random() * 50 - 25
    },
    data: {
      label: control.label,
      type: control.type,
      icon: control.icon
    },
  }
  addNodes([newNode])
}

const removeNode = (id) => {
  removeNodes([id])
}

const onConnect = (params) => {
  addEdges([{
    ...params,
    id: `e_${params.source}-${params.target}`,
    type: 'smoothstep',
    animated: true,
    style: { stroke: '#555' }
  }])
}

const onNodeDoubleClick = async (event) => {
  const { node } = event
  if (node.data.type === 'agent') {
    // 智能体节点双击弹窗，输入节点需要的信息，并显示输出信息
    try {
      let message = '<div style="margin-bottom:8px;">请输入该智能体节点的参数信息</div>';
      message += `<div style=\"color:#409eff;\">当前输出信息：</div>`;
      if (node.data.output) {
        message += `<pre style=\"background:#f5f7fa;padding:8px;border-radius:4px;max-width:400px;white-space:pre-wrap;word-break:break-all;\">${node.data.output}</pre>`;
      } else {
        message += `<div style=\"color:#909399;padding:8px;\">暂无输出信息</div>`;
      }
      const { value } = await ElMessageBox.prompt(
        message,
        '编辑智能体节点',
        {
          confirmButtonText: '确定',
          cancelButtonText: '取消',
          inputValue: node.data.info || '',
          inputPlaceholder: '请输入节点所需信息',
          dangerouslyUseHTMLString: true,
        }
      )
      const targetNode = findNode(node.id)
      if (targetNode) {
        targetNode.data.info = value
      }
    } catch (e) {}
  } else {
    // 控制节点逻辑保持原样
    try {
      const { value } = await ElMessageBox.prompt('请输入新的节点名称', '编辑节点', {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        inputValue: node.data.label,
      })
      const targetNode = findNode(node.id)
      if (targetNode) {
        targetNode.data.label = value
      }
    } catch (e) { }
  }
}

const onPaneReady = (instance) => {
  flowInstance.value = instance
}

const getNodeIcon = (type) => {
  switch(type) {
    case 'start': return '🚀'
    case 'process': return '⚙️'
    case 'end': return '🏁'
    case 'agent': return '🤖'
    default: return '📄'
  }
}

// 消息历史数组，存储所有交互消息
const messages = ref([])

const handleRun = () => {
  messages.value = []  // 每次运行前清空消息历史

  // 1. 生成拓扑分层结构
  // 通过是否存在 `source` 和 `target` 字段区分 edge 和 node
  const nodes = elements.value.filter(el => !(el && el.source !== undefined && el.target !== undefined));
  const edges = elements.value.filter(el => (el && el.source !== undefined && el.target !== undefined));

  console.log('nodes array:', nodes); // 打印levels数组内部信息
  console.log('edges array:', edges); // 打印levels数组内部信息

  const inDegree = {};
  const outEdges = {};
  nodes.forEach(node => {
    inDegree[node.id] = 0;
    outEdges[node.id] = [];
  });
  edges.forEach(edge => {
    if (inDegree[edge.target] !== undefined) inDegree[edge.target]++;
    if (outEdges[edge.source]) outEdges[edge.source].push(edge.target);
  });

  // 层次分组
  const levels = [];
  let currentLevel = nodes.filter(node => inDegree[node.id] === 0).map(node => node.id);
  const visited = new Set();
  while (currentLevel.length > 0) {
    levels.push([...currentLevel]);
    const nextLevel = [];
    for (const nodeId of currentLevel) {
      visited.add(nodeId);
      for (const targetId of outEdges[nodeId]) {
        inDegree[targetId]--;
        if (inDegree[targetId] === 0) {
          nextLevel.push(targetId);
        }
      }
    }
    currentLevel = nextLevel;
  }

  console.log('Levels array:', levels); // 打印levels数组内部信息

  // 2. 定义节点执行逻辑（动态组合消息历史）
  // 辅助：递归获取所有父节点（依赖节点，去重，按依赖顺序）
  const getParentNodes = (nodeId, edges, visited = new Set()) => {
    let result = [];
    for (const edge of edges) {
      if (edge.target === nodeId && !visited.has(edge.source)) {
        visited.add(edge.source);
        // 先递归父节点的父节点
        result = result.concat(getParentNodes(edge.source, edges, visited));
        // 再加上当前父节点
        result.push(edge.source);
      }
    }
    return result;
  };

  const runNode = async (nodeId) => {
    const node = elements.value.find(el => el.id === nodeId && !(el && el.source !== undefined && el.target !== undefined));
    if (node) {
      try {
        // 组合消息历史：递归所有父节点的 info/output
        const parentNodeIds = getParentNodes(nodeId, edges);
        const messages = [];
        for (const prevId of parentNodeIds) {
          const prevNode = elements.value.find(el => el.id === prevId && !(el && el.source !== undefined && el.target !== undefined));
          if (prevNode) {
            if (prevNode.data && prevNode.data.info) {
              messages.push({ role: 'user', content: prevNode.data.info });
            }
            if (prevNode.data && prevNode.data.output) {
              messages.push({ role: 'system', content: prevNode.data.output });
            }
          }
        }
        // 当前节点 info 作为本轮 user 输入
        if (node.data.info) {
          messages.push({ role: 'user', content: node.data.info });
        }
        console.log('Messages array:', messages); // 添加日志打印messages数组

        // 如果是 agent 节点，发起 agent_call 请求
        if (node.data.type === 'agent' && node.data.agentId && user.value && user.value.id) {
          try {
            const params = {
              userId: user.value.id,
              agentId: node.data.agentId,
              messages
            };
            const result = await api.agent.callAgent(params);
            if (Array.isArray(result.messages)) {
              let outputContent = '';
              if (result.messages.length === 1 && result.messages[0].role === 'assistant') {
                outputContent = result.messages[0].content;
              } else {
                const assistantMsgs = result.messages.filter(m => m.role === 'assistant');
                if (assistantMsgs.length > 0) {
                  outputContent = assistantMsgs[assistantMsgs.length - 1].content;
                }
              }
              node.data.output = outputContent;
            } else {
              node.data.output = JSON.stringify(result);
            }
          } catch (err) {
            node.data.output = 'Agent 调用失败: ' + (err && err.message ? err.message : String(err));
          }
        }
      } finally {
        // loading 状态由上层按层管理，避免在这里清除
      }
    }
  };

  // 3. 按层串行执行，且在本层最后一个节点完成前，本层所有节点保持 loading 状态
  (async () => {
    for (const level of levels) {
      // 标记本层所有节点为 loading，保证 UI 同时显示运行中
      for (const nodeId of level) {
        const n = elements.value.find(el => el.id === nodeId && !(el && el.source !== undefined && el.target !== undefined));
        if (n) n.data.loading = true;
      }

      // 本层按顺序串行执行
      for (const nodeId of level) {
        await runNode(nodeId);
      }

      // 本层全部完成后，清除 loading 状态
      for (const nodeId of level) {
        const n = elements.value.find(el => el.id === nodeId && !(el && el.source !== undefined && el.target !== undefined));
        if (n) n.data.loading = false;
      }
      // await Promise.all(level.map(runNode));
    }
  })();
};
</script>

<style scoped>
.workflow-container {
  display: flex;
  flex-direction: column;
  height: 100vh;
  width: 100%;
  background-color: #f5f7fa;
}

/* --- 工具栏样式优化 --- */
.toolbar {
  height: 64px;
  padding: 0 24px;
  background: #ffffff;
  border-bottom: 1px solid #e4e7ed;
  display: flex;
  align-items: center;
  justify-content: space-between;
  box-shadow: 0 4px 12px rgba(0,0,0,0.05);
  z-index: 10;
}

.toolbar-left {
  display: flex;
  align-items: center;
  gap: 12px;
}

.back-btn {
  margin-right: 8px;
  padding: 6px 12px;
  font-weight: 500;
  transition: all 0.3s;
  border-radius: 6px;
}

.back-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(64, 158, 255, 0.2);
}

.logo-circle {
  width: 32px;
  height: 32px;
  background: #409eff;
  color: white;
  border-radius: 6px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  font-size: 14px;
}

.toolbar-left h3 {
  margin: 0;
  font-size: 18px;
  color: #303133;
  font-weight: 600;
}

/* --- 重点：下拉菜单美化区域 --- */
.toolbar-center {
  display: flex;
  justify-content: center;
}

/* 自定义触发器按钮样式 */
.fancy-trigger-btn {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 12px 8px 8px;
  background-color: #ecf5ff; /* 浅蓝背景 */
  border: 1px solid #d9ecff;
  border-radius: 24px; /* 胶囊形状 */
  cursor: pointer;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  color: #409eff;
  user-select: none;
}

.fancy-trigger-btn:hover {
  background-color: #409eff;
  border-color: #409eff;
  color: white;
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(64, 158, 255, 0.3);
}

.fancy-trigger-btn:active {
  transform: translateY(0);
}

.icon-box {
  width: 32px;
  height: 32px;
  background-color: #fff;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 18px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.05);
  transition: transform 0.3s;
}

.fancy-trigger-btn:hover .icon-box {
  transform: scale(1.05);
}

.trigger-text {
  font-weight: 600;
  font-size: 14px;
  padding-right: 4px;
}

.trigger-arrow {
  font-size: 12px;
  transition: transform 0.3s;
}

/* 下拉菜单内部样式 (注意：element-plus dropdown menu 是插入到 body 的，
   所以这里的样式可能需要深度选择器或者在全局样式中定义，
   但为了不破坏你的结构，我们尽量用内联类名控制) */

.dropdown-header {
  padding: 8px 16px;
  font-size: 12px;
  color: #909399;
  border-bottom: 1px solid #ebeef5;
  margin-bottom: 4px;
  font-weight: 500;
}

.styled-dropdown-item {
  padding: 10px 16px !important; /* 增加点击区域 */
  border-radius: 8px;
  margin: 2px 4px;
}

.dropdown-item-content {
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 100%;
  min-width: 200px;
  padding: 0 4px;
}

.agent-info-simple {
  flex: 1;
  display: flex;
  align-items: center;
}

.agent-name-small {
  font-size: 15px;
  font-weight: 600;
  color: #1f2937;
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
  letter-spacing: 0.5px;
  transition: all 0.3s;
}

.styled-dropdown-item:hover .agent-name-small {
  color: #409eff;
  font-weight: 700;
}

.add-icon-hint {
  font-size: 20px;
  color: #409eff;
  opacity: 0;
  transform: translateX(-8px);
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  font-weight: bold;
  background: white;
  border-radius: 50%;
  width: 24px;
  height: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 2px 6px rgba(64, 158, 255, 0.2);
}

/* 下拉项 Hover 效果 */
.styled-dropdown-item:hover .add-icon-hint {
  opacity: 1;
  transform: translateX(0);
}

.styled-dropdown-item:hover {
  background-color: #f0f9ff !important;
  transform: translateX(4px);
  border-radius: 12px;
}

.styled-dropdown-item {
  padding: 12px 20px !important;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.empty-dropdown {
  padding: 16px;
  text-align: center;
  color: #909399;
  font-size: 13px;
}

/* --- 保存按钮 --- */
.save-btn {
  padding: 8px 20px;
  font-weight: 600;
  border-radius: 6px;
  box-shadow: 0 2px 6px rgba(103, 194, 58, 0.2);
}

.run-btn {
  padding: 8px 20px;
  font-weight: 600;
  border-radius: 6px;
  box-shadow: 0 2px 6px rgba(64, 158, 255, 0.2);
}

.canvas-wrapper {
  flex: 1;
  position: relative;
  overflow: hidden;
  background-color: #f0f2f5;
}

/* --- 节点样式 (保持不变) --- */
.custom-node-shell {
  padding: 10px 20px;
  border-radius: 8px;
  background: #fff;
  border: 1px solid #dcdfe6;
  box-shadow: 0 4px 10px rgba(0,0,0,0.08); /* 阴影加深 */
  min-width: 140px;
  text-align: center;
  position: relative;
  transition: all 0.3s ease;
  cursor: grab;
}

.custom-node-shell:active { cursor: grabbing; }

.custom-node-shell.selected {
  border-color: #409eff;
  box-shadow: 0 0 0 3px rgba(64, 158, 255, 0.2);
}

.custom-node-shell.start { border-left: 5px solid #67c23a; }
.custom-node-shell.process { border-left: 5px solid #409eff; }
.custom-node-shell.end { border-left: 5px solid #f56c6c; }

.node-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  justify-content: center;
  font-size: 14px;
  color: #333;
  font-weight: 500;
}

.agent-avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  object-fit: cover;
  border: 2px solid #e4e7ed;
}

.custom-node-shell.agent {
  border-left: 5px solid #909399;
}

.node-label {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  max-width: 120px;
}

.delete-handle {
  position: absolute;
  top: -8px;
  right: -8px;
  width: 22px;
  height: 22px;
  background: #f56c6c;
  color: white;
  border-radius: 50%;
  font-size: 16px;
  line-height: 20px;
  text-align: center;
  cursor: pointer;
  z-index: 10;
  box-shadow: 0 2px 4px rgba(0,0,0,0.2);
  border: 2px solid #fff;
}

.delete-handle:hover {
  background: #ff4949;
  transform: scale(1.1);
}

.port-handle {
  width: 10px;
  height: 10px;
  background: #409eff;
  border: 2px solid #fff; /* 增加白色描边让端口更清晰 */
}

/* 加载中动画样式 */
.node-loading-spinner {
  position: absolute;
  top: 50%;
  left: 50%;
  width: 22px;
  height: 22px;
  margin-left: -11px;
  margin-top: -11px;
  border: 3px solid #c6e2ff;
  border-top: 3px solid #409eff;
  border-radius: 50%;
  animation: node-spin 0.8s linear infinite;
  z-index: 2;
  background: transparent;
}

@keyframes node-spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}
</style>