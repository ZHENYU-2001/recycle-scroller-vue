<template>
  <div class="recycle-scroller" ref="container" :style="containerStyle" @scroll="handleScroll">
    <div class="recycle-scroller__content" :style="{ height: totalSize + 'px' }">
      <div
        v-for="itemData in pool"
        :key="itemData.item[keyField]"
        class="recycle-scroller__item"
        :style="{ transform: `translateY(${itemData.position}px)` }"
      >
        <slot :item="itemData.item" :index="itemData.index"></slot>
      </div>
    </div>
  </div>
</template>

<script>
/**
 * RecycleScroller - 高性能虚拟滚动组件
 * 用于渲染大量列表数据，只渲染可见项目以提升性能
 */
export default {
  name: 'RecycleScroller',
  props: {
    /**
     * 数据数组
     */
    items: {
      type: Array,
      default: () => [],
      required: true,
    },
    /**
     * 每项固定高度（px）
     */
    itemSize: {
      type: Number,
      default: 50,
      required: true,
    },
    /**
     * 唯一键字段名
     */
    keyField: {
      type: String,
      default: 'id',
    },
    /**
     * 缓冲区大小（额外渲染的项目数，防止滚动时空白）
     */
    buffer: {
      type: Number,
      default: 10,
    },
    /**
     * 容器高度（px），如果不传则使用CSS设置
     */
    height: {
      type: Number,
      default: null,
    },
  },
  data() {
    return {
      pool: [], // 渲染池
    };
  },
  computed: {
    totalSize() {
      return this.items.length * this.itemSize;
    },
    containerStyle() {
      return this.height ? { height: this.height + 'px' } : {};
    },
  },
  mounted() {
    this.updatePool();
    this.$emit('mounted', this);
  },
  methods: {
    handleScroll() {
      this.updatePool();
      this.$emit('scroll', {
        scrollTop: this.$refs.container.scrollTop,
        scrollHeight: this.$refs.container.scrollHeight,
        clientHeight: this.$refs.container.clientHeight,
      });
    },
    updatePool() {
      const container = this.$refs.container;
      const scrollTop = container.scrollTop;
      const containerHeight = container.clientHeight;

      const startIndex = Math.floor(scrollTop / this.itemSize);
      const visibleCount = Math.ceil(containerHeight / this.itemSize);
      const endIndex = Math.min(
        startIndex + visibleCount + this.buffer,
        this.items.length - 1
      );

      // 使用 slice + map 优化
      this.pool = this.items.slice(startIndex, endIndex + 1).map((item, index) => ({
        item,
        index: startIndex + index,
        position: (startIndex + index) * this.itemSize,
      }));

      this.$emit('visible-change', {
        startIndex,
        endIndex,
        pool: this.pool,
      });
    },
    /**
     * 滚动到指定索引
     */
    scrollToIndex(index) {
      const position = index * this.itemSize;
      this.$refs.container.scrollTop = position;
    },
    /**
     * 滚动到指定位置
     */
    scrollToPosition(position) {
      this.$refs.container.scrollTop = position;
    },
  },
};
</script>

<style scoped>
.recycle-scroller {
  overflow-y: auto;
  position: relative;
}

.recycle-scroller__content {
  position: relative;
}

.recycle-scroller__item {
  position: absolute;
  width: 100%;
  box-sizing: border-box;
}
</style>