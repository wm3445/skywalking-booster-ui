<!-- Licensed to the Apache Software Foundation (ASF) under one or more
contributor license agreements.  See the NOTICE file distributed with
this work for additional information regarding copyright ownership.
The ASF licenses this file to You under the Apache License, Version 2.0
(the "License"); you may not use this file except in compliance with
the License.  You may obtain a copy of the License at
  http://www.apache.org/licenses/LICENSE-2.0
Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License. -->
<template>
  <!-- 添加SIP时序图弹框 -->
  <el-dialog
      v-model="sipDialogVisible"
      title="SIP时序图"
      width="100%"
      :destroy-on-close="true"
      :close-on-click-modal="false"
  >
    <SipSequenceDiagram :messages="sipMessages" />
  </el-dialog>
  <div class="trace-detail" v-loading="loading">
    <div class="trace-detail-wrapper clear" v-if="traceStore.currentTrace.endpointNames">
      <h5 class="mb-5 mt-0">
        <span class="vm">{{ traceStore.currentTrace.endpointNames[0] }}</span>
        <div class="trace-log-btn">
          <el-button
              size="small"
              class="mr-10"
              type="primary"
              @click="showSipTimeline"
          >
            SIP时序图
          </el-button>
          <el-button size="small" class="mr-10" type="primary" @click="searchTraceLogs">
            {{ t("viewLogs") }}
          </el-button>
        </div>
      </h5>
      <div class="mb-5 blue">
        <Selector
          size="small"
          :value="
            traceStore.currentTrace.traceIds &&
            traceStore.currentTrace.traceIds[0] &&
            traceStore.currentTrace.traceIds[0].value
          "
          :options="traceStore.currentTrace.traceIds"
          @change="changeTraceId"
          class="trace-detail-ids"
        />
        <Icon class="cp ml-5" iconName="copy" @click="handleClick" />
      </div>
      <div class="flex-h item">
        <div>
          <div class="tag mr-5">{{ t("start") }}</div>
          <span class="mr-15 sm">
            {{ dateFormat(parseInt(traceStore.currentTrace.start)) }}
          </span>
          <div class="tag mr-5">{{ t("duration") }}</div>
          <span class="mr-15 sm">{{ traceStore.currentTrace.duration }} ms</span>
          <div class="tag mr-5">{{ t("spans") }}</div>
          <span class="sm">{{ traceStore.traceSpans.length }}</span>
        </div>
        <div>
          <el-button class="grey" size="small" :class="{ ghost: displayMode !== 'List' }" @click="displayMode = 'List'">
            <Icon class="mr-5" size="sm" iconName="list-bulleted" />
            {{ t("list") }}
          </el-button>
          <el-button class="grey" size="small" :class="{ ghost: displayMode !== 'Tree' }" @click="displayMode = 'Tree'">
            <Icon class="mr-5" size="sm" iconName="issue-child" />
            {{ t("tree") }}
          </el-button>
          <el-button
            class="grey"
            size="small"
            :class="{ ghost: displayMode !== 'Table' }"
            @click="displayMode = 'Table'"
          >
            <Icon class="mr-5" size="sm" iconName="table" />
            {{ t("table") }}
          </el-button>
          <el-button
            class="grey"
            size="small"
            :class="{ ghost: displayMode !== 'Statistics' }"
            @click="displayMode = 'Statistics'"
          >
            <Icon class="mr-5" size="sm" iconName="statistics-bulleted" />
            {{ t("statistics") }}
          </el-button>
        </div>
      </div>
    </div>
    <div class="no-data" v-else>{{ t("noData") }}</div>
    <div class="trace-chart">
      <component
        v-if="traceStore.currentTrace.endpointNames"
        :is="displayMode"
        :data="traceStore.traceSpans"
        :traceId="traceStore.currentTrace.traceIds[0].value"
        :showBtnDetail="false"
        :headerType="WidgetType.Trace"
      />
    </div>
  </div>
</template>
<script lang="ts">
  import { ref, defineComponent, inject } from "vue";
  import { useI18n } from "vue-i18n";
  import { useTraceStore } from "@/store/modules/trace";
  import type { Option } from "@/types/app";
  import copy from "@/utils/copy";
  import graphs from "./components/index";
  import { ElMessage } from "element-plus";
  import getDashboard from "@/hooks/useDashboardsSession";
  import type { LayoutConfig } from "@/types/dashboard";
  import { dateFormat } from "@/utils/dateFormat";
  import { useAppStoreWithOut } from "@/store/modules/app";
  import { WidgetType } from "@/views/dashboard/data";
  import SipTimeline from "@/components/SipSequenceDiagram.vue";

  // 添加SipEvent接口定义
  interface SipEvent {
    method: string;
    sipFrom: string;
    sipTo: string;
    source: string;
    target: string;
    time: string;
    content: string;
  }

  const sipMessages = [
    {
      "id": 1,
      "time": "2025-08-19T16:30:45.222",
      "from": "serverB",
      "to": "ServiceC",
      "content": "INVITE sip:1012@192.168.0.24:5060 SIP/2.0\nVia: SIP/2.0/UDP 192.168.0.201\nCall-ID: 8a7f6e5d4c3b@serviceA\nCSeq: 1 INVITE",
      "type": "INVITE",
      "iccCallId": "7376363663-3983838384-4040494-49049",
      "sipCallId":""
    },
    {
      "id": 2,
      "time": "2025-08-19T16:30:45.111",
      "from": "ServiceA",
      "to": "serverB",
      "content": "INVITE sip:1012@domain.com SIP/2.0\nVia: SIP/2.0/UDP 192.168.1.131:5060\nCall-ID: 8a7f6e5d4c3b@serviceA\nCSeq: 1 INVITE\nContent-Type: application/sdp",
      "type": "INVITE",
      "iccCallId": "7376363663-3983838384-4040494-49049",
      "sipCallId":""
    },
    {
      "id": 3,
      "time": "2025-08-19T16:30:45.777",
      "from": "ServiceC",
      "to": null,
      "content": "INVITE sip:1012@domain.com SIP/2.0\nVia: SIP/2.0/UDP 192.168.1.131:5060\nCall-ID: 8a7f6e5d4c3b@serviceA\nCSeq: 1 INVITE\nContent-Type: application/sdp",
      "type": "INVITE",
      "iccCallId": "7376363663-3983838384-4040494-49049",
      "sipCallId":""
    },
    {
      "id": 4,
      "time": "2025-08-19T16:30:47.111",
      "from": "ServiceC",
      "to": "serverB",
      "content": "INVITE sip:1012@domain.com SIP/2.0\nVia: SIP/2.0/UDP 192.168.1.131:5060\nCall-ID: 8a7f6e5d4c3b@serviceA\nCSeq: 1 INVITE\nContent-Type: application/sdp",
      "type": "200",
      "iccCallId": "7376363663-3983838384-4040494-49049",
      "sipCallId":""
    },
    {
      "id": 5,
      "time": "2025-08-19T16:30:47.111",
      "from": "serverB",
      "to": "ServiceA",
      "content": "INVITE sip:1012@domain.com SIP/2.0\nVia: SIP/2.0/UDP 192.168.1.131:5060\nCall-ID: 8a7f6e5d4c3b@serviceA\nCSeq: 1 INVITE\nContent-Type: application/sdp",
      "type": "BYE",
      "iccCallId": "7376363663-3983838384-4040494-49049",
      "sipCallId":""
    },

    {
      "id": 6,
      "time": "2025-08-19T16:32:47.111",
      "from": "serverB",
      "to": "ServiceD",
      "content": "INVITE sip:1012@domain.com SIP/2.0\nVia: SIP/2.0/UDP 192.168.1.131:5060\nCall-ID: 8a7f6e5d4c3b@serviceA\nCSeq: 1 INVITE\nContent-Type: application/sdp",
      "type": "BYE",
      "iccCallId": "7376363663-3983838384-4040494-49049",
      "sipCallId":""
    },
    {
      "id": 7,
      "time": "2025-08-19T16:40:47.111",
      "from": "serverD",
      "to": "ServiceA",
      "content": "INVITE sip:1012@domain.com SIP/2.0\nVia: SIP/2.0/UDP 192.168.1.131:5060\nCall-ID: 8a7f6e5d4c3b@serviceA\nCSeq: 1 INVITE\nContent-Type: application/sdp",
      "type": "BYE",
      "iccCallId": "7376363663-3983838384-4040494-49049",
      "sipCallId":""
    },
  ]

  const props = {
    serviceId: { type: String, default: "" },
  };

  export default defineComponent({
    name: "TraceDetail",
    components: {
      ...graphs,
      SipTimeline
    },
    props,
    setup(props) {
      const appStore = useAppStoreWithOut();
      /*global Recordable */
      const options: Recordable<LayoutConfig> = inject("options") || {};
      const { t } = useI18n();
      const traceStore = useTraceStore();
      const loading = ref<boolean>(false);
      const traceId = ref<string>("");
      const displayMode = ref<string>("List");

      const sipDialogVisible = ref(false);
      // 显示SIP时序图弹框
      async function showSipTimeline() {
        sipDialogVisible.value = true;

      }

      function handleClick() {
        copy(traceId.value || traceStore.currentTrace.traceIds[0].value);
      }

      async function changeTraceId(opt: Option[]) {
        traceId.value = opt[0].value;
        loading.value = true;
        const res = await traceStore.getTraceSpans({ traceId: opt[0].value });
        if (res.errors) {
          ElMessage.error(res.errors);
        }
        loading.value = false;
      }

      async function searchTraceLogs() {
        const { associationWidget } = getDashboard();
        associationWidget(
          (options.id as any) || "",
          {
            sourceId: options?.id || "",
            traceId: traceId.value || traceStore.currentTrace.traceIds[0].value,
            id: props.serviceId || undefined,
          },
          WidgetType.Log,
        );
      }
      return {
        traceStore,
        displayMode,
        dateFormat,
        changeTraceId,
        handleClick,
        t,
        searchTraceLogs,
        appStore,
        loading,
        traceId,
        WidgetType,
        sipDialogVisible,
        showSipTimeline,
        sipMessages
      };
    },
  });
</script>
<style lang="scss" scoped>
  .trace-detail {
    flex: 1;
    height: 100%;
    overflow: hidden;
  }

  .trace-chart {
    height: calc(100% - 95px);
    overflow: auto;
  }

  .trace-detail-wrapper {
    font-size: $font-size-smaller;
    padding: 5px 10px;
    border-bottom: 1px solid $border-color-primary;
    width: 100%;
    height: 95px;

    .grey {
      color: #fff;
      background-color: $active-background;
    }

    .ghost {
      cursor: pointer;
      background: rgb(0 0 0 / 30%);
    }
  }

  .item {
    justify-content: space-between;
  }

  .trace-detail-ids {
    background-color: rgb(0 0 0 / 0%);
    outline: 0;
    border-style: unset;
    color: inherit;
    border: 1px solid;
    border-radius: 4px;
    width: 300px;
  }

  .trace-log-btn {
    float: right;
  }

  .tag {
    display: inline-block;
    border-radius: 4px;
    padding: 0 7px;
    background-color: #40454e;
    color: #eee;
  }

  .no-data {
    padding-top: 50px;
    width: 100%;
    text-align: center;
  }
</style>
