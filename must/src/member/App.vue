<template>
  <div v-if="shell" class="wa">
    <div class="head"></div>
    <div id="nav1" ref="nav">
      <ul class="menusm">
        <li v-for="(item, index) in menu" :key="index" :class="topClass(item, index)"
            @mouseenter="enterMenu(index)" @mouseleave="leaveMenu(index)">
          <template v-if="item.separator"><img :src="'/ee/images/bb.png'"></template>
          <template v-else>
            <router-link v-if="item.to" :to="item.to" :class="linkClass(index)" :title="item.title" @click.native="closeMenu">{{ item.label }}</router-link>
            <a v-else :href="item.href || ''" :class="linkClass(index)" :title="item.title"
               :aria-haspopup="item.children ? 'true' : null"
               :aria-expanded="item.children ? String(isMenuOpen(index)) : null"
               @click="onTopClick(item, index, $event)">{{ item.label }}</a>
            <ul v-if="item.children" class="children" :style="{ display: isMenuOpen(index) ? 'block' : 'none' }"
                @mouseenter="enterMenu(index)" @mouseleave="leaveMenu(index)">
              <li v-for="(child, ci) in item.children" :key="ci" :class="{ ms_last: ci === item.children.length - 1, ms_first: ci === 0 }">
                <router-link v-if="child.to" :to="child.to" :title="child.title" @click.native="closeMenu">{{ child.label }}</router-link>
                <a v-else :href="child.href || ''" :title="child.title" @click="openChild(child, $event)">{{ child.label }}</a>
              </li>
            </ul>
          </template>
        </li>
      </ul>
    </div>
    <div class="nomo"></div>
    <table width="100%" border="0" cellpadding="0" cellspacing="0" :style="bg.main">
      <tr>
        <td width="0" height="0" align="left" valign="top">
          <table width="80" border="0" cellpadding="0" cellspacing="0">
            <tr>
              <td width="8" align="left" valign="top" :style="bg.left"></td>
              <td width="1000" height="44" align="center" valign="top">
                <div class="con">
                  <div class="rug">
                    <div class="rug_02"><marquee direction="left" scrollamount="5" width="956" @mouseover="$event.target.stop()" @mouseout="$event.target.start()"><img :src="'/ee/images/fff.png'" width="22" height="13">{{ shell.marquee }}</marquee></div>
                  </div>
                  <div class="contt">
                    <div class="conttt">{{ shell.name }} 您好
                      歡迎再次光臨逢甲電機系系友會。
                      <hr>
                      <!-- 封鎖／未審核會員（issue 019）：只掛載資料填寫頁，其餘路由（含首頁）只顯示審核中訊息，不掛載元件也不發資料請求 -->
                      <div v-if="restricted && !restrictedRouteOpen" class="nomo"><p>管理員審核身分中</p></div>
                      <div v-else class="nomo"><router-view :shell="shell"></router-view></div>
                    </div>
                  </div>
                </div>
              </td>
              <td width="8" align="left" :style="bg.right">&nbsp;</td>
            </tr>
          </table>
        </td>
      </tr>
      <tr><td height="0" align="center" valign="top"><img :src="'/ee/images/ff_08.jpg'" width="977" height="17"></td></tr>
    </table>
  </div>
  <p v-else-if="error" style="padding: 20px">{{ error }}</p>
</template>

<script>
import { memberApi } from './api';
import { errorText } from './util';

const sep = { separator: true };
const HOVER_CLOSE_DELAY_MS = 180;
// 受限會員可掛載的頁面（issue 019）；首頁改由 App 直接顯示審核中訊息
const RESTRICTED_OPEN_PATHS = ['/basic', '/advanced', '/experience'];

export default {
  data() {
    // 以動態樣式引用同源圖片，避免建置時被當成本機檔案解析
    const bg = file => 'url(/ee/images/' + file + ')';
    return {
      shell: null, error: '', hover: -1, pinned: -1, closeTimer: null,
      bg: {
        main: { background: bg('bg04_16.jpg') + ' repeat-y' },
        left: { background: bg('22_08.jpg') + ' no-repeat' },
        right: { background: bg('sh_11.jpg') + ' no-repeat' }
      }
    };
  },
  computed: {
    // 封鎖會員（-1）與未審核會員（0）使用相同受限畫面；停權（-2）由 API 401 導回登入頁
    restricted() {
      const c = this.shell && this.shell.confirm;
      return c === -1 || c === 0;
    },
    restrictedRouteOpen() {
      return RESTRICTED_OPEN_PATHS.includes(this.$route.path);
    },
    menu() {
      const s = this.shell;
      const dataEntry = [
        { label: '§ 基本資料修改', title: '基本資料修改', to: '/basic' },
        { label: '§ 進階資料修改', title: '進階資料修改', to: '/advanced' },
        { label: '§ 經驗資料修改', title: '經驗資料修改', to: '/experience' }
      ];
      if (this.restricted) {
        return [
          { label: '§ 首頁', title: '首頁', to: '/' }, sep,
          { label: '§ 系友資料填寫', children: dataEntry }, sep,
          { label: '§ 登出', title: '登出', href: '/ee/logout.php' }
        ];
      }
      const affairs = [
        { label: '§ 系友會規章', title: '系友會規章', open: '/ee/File/Articles of Association 20090620.pdf' },
        { label: '§ 現任理監事', title: '現任理監事', open: '/ee/File/DirectorsandSupervisors.pdf' },
        { label: '§ 歷任理監事', title: '歷任理監事', open: '/ee/File/ex_DirectorsandSupervisors.pdf' },
        { label: '§ 會議記錄', title: '會議記錄', open: 'http://etouch.ee.fcu.edu.tw/wordpress/?page_id=88' },
        { label: '§ 系友會財務', title: '系友會財務', open: '/ee/File/Finance.pdf' },
        { label: '§ 歷屆捐款', title: '歷屆捐款', open: '/ee/File/Donation.pdf' },
        { label: '§ 活動相片', title: '活動相片', open: 'http://etouch.ee.fcu.edu.tw/photo/' },
        { label: '§ 系友會部落格', title: '系友會部落格', open: 'http://etouch.ee.fcu.edu.tw/wordpress/' }
      ];
      // 後台管理（issue 006）：僅管理員看到入口，頁面本身與 API 也在伺服器端檢查管理員身分
      const admin = [
        ['mail-single', '寄信件功能(單一)', '寄信件功能'], ['mail', '寄信件功能', '寄信件功能'],
        ['mail-jobs', '寄信功能', '寄信功能'],
        ['mail-templates', '寄件範本', '寄件範本'],
        ['message-post', '公佈欄', '公佈欄'], ['confirm', '會員權限確認', '會員權限確認'],
        ['marquee', '跑馬燈', '跑馬燈'], ['change-log', '會員修改紀錄', '會員修改紀錄'],
        ['update-file', '發佈會務修改專區', '發佈會務修改專區'], ['sql-check', '資料庫檢查', '資料庫檢查']
      ].map(([path, label, title]) => ({ label: '§ ' + label, title, to: '/admin/' + path }));
      const items = [
        { label: '§ 首頁', title: '公佈欄', to: '/' }, sep,
        { label: '§ 會務專區', children: s.approved ? affairs : null }, sep,
        {
          label: '§ 系友資料', children: [
            ...dataEntry,
            { label: '§ 系友資料查詢', title: '系友資料查詢', to: '/directory' },
            { label: '§ 數據統計', title: '數據統計', to: '/statistics' }
          ]
        }, sep,
        { label: '§ 工商服務平台', href: '/ee/Industry' }, sep,
        { label: '§ 留言板', title: '留言板', to: '/board' }
      ];
      if (s.isAdmin) items.push(sep, { label: '§ 後台管理', title: '後台管理', children: admin });
      items.push(sep, {
        label: '§ 隱私及操作', title: '隱私及操作', children: [
          { label: '§ 隱私權聲明', title: '隱私權聲明', open: '/ee/File/Privacy.pdf' },
          { label: '§ 填寫說明', title: '填寫說明', to: '/instruction' }
        ]
      }, sep, { label: '§ 登出', title: '登出', href: '/ee/logout.php' });
      return items;
    }
  },
  async created() {
    try {
      this.shell = (await memberApi.shell()).data;
    } catch (error) {
      this.error = errorText(error, '無法載入會員系統，請稍後再試。');
    }
  },
  mounted() {
    document.addEventListener('click', this.onDocumentClick);
  },
  beforeDestroy() {
    this.clearCloseTimer();
    document.removeEventListener('click', this.onDocumentClick);
  },
  methods: {
    isMenuOpen(index) {
      return this.hover === index || this.pinned === index;
    },
    clearCloseTimer() {
      if (this.closeTimer) {
        clearTimeout(this.closeTimer);
        this.closeTimer = null;
      }
    },
    enterMenu(index) {
      this.clearCloseTimer();
      this.hover = index;
      if (this.pinned !== -1 && this.pinned !== index) {
        this.pinned = -1;
      }
    },
    leaveMenu(index) {
      this.clearCloseTimer();
      this.closeTimer = setTimeout(() => {
        if (this.hover === index) {
          this.hover = -1;
        }
        this.closeTimer = null;
      }, HOVER_CLOSE_DELAY_MS);
    },
    closeMenu() {
      this.clearCloseTimer();
      this.hover = -1;
      this.pinned = -1;
    },
    onDocumentClick(event) {
      if (this.hover === -1 && this.pinned === -1) return;
      const nav = this.$refs.nav;
      if (nav && !nav.contains(event.target)) {
        this.closeMenu();
      }
    },
    topClass(item, index) {
      // 與舊選單的 menusm.js 相同：所有頂層 li（含分隔圖）都有 ms_top
      return {
        ms_top: true, ms_havesubmenu: !!item.children, ms_hover: this.isMenuOpen(index),
        ms_first: index === 0, ms_last: index === this.menu.length - 1
      };
    },
    linkClass(index) {
      return { ms_top: true, ms_hover: this.isMenuOpen(index) };
    },
    onTopClick(item, index, event) {
      if (item.children) {
        event.preventDefault();
        this.clearCloseTimer();
        if (this.pinned === index) {
          this.pinned = -1;
          this.hover = -1;
        } else {
          this.pinned = index;
          this.hover = index;
        }
        return;
      }
      this.open(item, event);
    },
    openChild(child, event) {
      this.closeMenu();
      this.open(child, event);
    },
    open(item, event) {
      if (item.open) {
        event.preventDefault();
        window.open(item.open);
      } else if (!item.href) {
        event.preventDefault();
      }
    }
  }
};
</script>
<style scoped>
/* 確保載入 Bootstrap 4 border-box 後，頂部選單仍維持原 content-box 高度 (32px) 與無縫銜接 */
#nav1,
#nav1 * {
  box-sizing: content-box;
}
#nav1 ul li a.ms_top {
  line-height: 14px;
}
#nav1 ul li ul.children::before {
  content: "";
  position: absolute;
  top: -8px;
  left: 0;
  right: 0;
  height: 8px;
}
</style>
