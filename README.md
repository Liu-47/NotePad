# NotePad 记事本应用

基于 Android 官方 NotePad 示例改造的记事本应用。引入 ContentProvider + SQLite 作为数据层，并在原版基础上扩展了分类、排序、主题、长按菜单和自动标题五项功能。

| 项目 | 值 |
|---|---|
| 包名 | `com.example.android.notepad` |
| Provider Authority | `com.google.provider.NotePad` |
| compileSdk / minSdk | 37 / 23 |
| 构建工具 | AGP 9.3.0 + Gradle 9.5.0 |
| 数据库 | `note_pad.db`（版本 2） |

## 一、功能总览

| # | 功能 | 类型 | 说明 |
|---|---|---|---|
| 1 | 列表显示时间戳 | 基本（5 分） | 按修改时间显示「今天 12:08 / 昨天 11:08 / 11月22日 14:08」三级相对格式 |
| 2 | 内容搜索 | 基本（5 分） | 标题 + 正文模糊匹配，可与分类筛选叠加 |
| 3 | 笔记分类 | 扩展 | 五个分类（默认/工作/生活/学习/重要），彩色徽章 + 标签筛选 |
| 4 | 列表排序 | 扩展 | 四种方式：修改时间升降、创建时间、标题 A→Z |
| 5 | 主题切换 | 扩展 | 四套配色：浅色蓝 / 浅色纸黄 / 深色 / 浅色绿 |
| 6 | 长按菜单 | 扩展 | 打开 / 设置分类 / 复制 / 删除 |
| 7 | 自动标题 | 扩展 | 标题为空时，取正文第一行前 30 字作为标题 |

## 二、运行方式

**Android Studio（推荐）**

1. 打开项目根目录 `NotePad/`，等待 Gradle Sync 完成
2. 选择模拟器或真机，点击 Run ▶

**命令行**

```bash
cd NotePad
export JAVA_HOME="D:/Android Studio/jbr"   # 必须是 JDK 17+
./gradlew :app:assembleDebug
```

产物：`app/build/outputs/apk/debug/app-debug.apk`

> 项目路径含中文，所以 `gradle.properties` 里开启了 `android.overridePathCheck=true`。

## 三、界面与功能演示

### 3.1 笔记列表与时间戳

![笔记列表](README_images/01-list.png)

列表每行三部分：左侧色条 = 分类，中间 = 标题 + 正文摘要，右侧 = 修改时间，下方 = 分类徽章。

时间戳按距今远近分三级（`NotesList.getTimeLabel()`）：

| 距今 | 格式 | 示例 |
|---|---|---|
| 今天 | `HH:mm` | `12:08` |
| 昨天 | `昨天 HH:mm` | `昨天 11:08` |
| 更早 | `M月d日 HH:mm` | `11月22日 14:08` |

这样既省空间，又比纯年月日更容易判断新旧。底部统计条同步显示总条数和当前排序方式。

### 3.2 内容搜索

![搜索 SQL](README_images/02-search.png)

输入 `SQL` 同时命中标题（SQL Priority Trap）和正文（direct SQLite），底部提示「找到 2 条」。

搜索与分类筛选可叠加，核心是一段带括号的 WHERE 拼接：

```java
// 关键字同时匹配标题和正文
selection.append("(").append(COLUMN_NAME_TITLE).append(" LIKE ? OR ")
         .append(COLUMN_NAME_NOTE).append(" LIKE ?)");
args.add(like);
args.add(like);
```

**这里有个坑**：`A AND B OR C` 中 AND 优先级高于 OR，会变成 `(A AND B) OR C`，导致分类筛选失效。所以两个 LIKE 必须用括号包起来。

![空状态](README_images/16-empty.png)

搜不到时中间提示「没有找到匹配的笔记」，与「库里真没笔记」的空状态文案区分开。

### 3.3 笔记分类

![分类筛选](README_images/03-category.png)

点击顶部标签按分类过滤，当前选中项高亮。分类存为 `category` 整数字段，五个值对应五种颜色。

![设置分类](README_images/12-set-category.png)

长按任意笔记 → 设置分类，单选对话框直接改 `category` 字段，改完 notifyChange 列表立即刷新。

### 3.4 列表排序

![排序菜单](README_images/04-menu.png)

右上角溢出菜单包含新建、粘贴、排序、主题四项。

![排序对话框](README_images/05-sort-dialog.png)

排序只改 `ContentResolver.query()` 的 `orderBy` 参数，不动数据库，切换成本就是一次普通查询。

![标题排序结果](README_images/06-sort-result.png)

选择「标题（A→Z）」后的效果，按字母序排列。排序状态通过 `onSaveInstanceState` 保存，屏幕旋转不丢。

### 3.5 主题切换

![主题对话框](README_images/07-theme-dialog.png)

四套配色，选择后写入 SharedPreferences 并 `recreate()`，所有控件按新配色重绘。

| 浅色·蓝（默认） | 浅色·纸黄 |
|---|---|
| ![浅色蓝](README_images/01-list.png) | ![纸黄](README_images/09-theme-paper.png) |

![深色主题](README_images/08-theme-dark.png)

深色主题连状态栏、分割线、分类徽章的底色都跟着变，不是简单反色。

### 3.6 长按操作菜单

![长按菜单](README_images/11-longpress.png)

长按列表项弹出上下文菜单，标题显示当前笔记名，四个操作：打开、设置分类、复制、删除。

### 3.7 自动标题

![新建笔记](README_images/13-new-note.png)

新建笔记初始标题为「新建笔记」，编辑区是带横线的便签纸样式。

![输入正文](README_images/14-autotitle.png)

只输入正文「Shopping list for the weekend」，不填标题。

![保存后](README_images/15-autotitle-result.png)

按保存后，标题自动变成正文第一行（截断到 30 字），列表顶部就是这条新笔记。

### 3.8 笔记详情

![笔记详情](README_images/10-detail.png)

详情页顶栏显示**创建于 / 修改于**两个时间点，右侧是分类徽章，正文保留原换行。

## 四、技术实现要点

### 4.1 数据层：ContentProvider

```
UI (NotesList / NoteEditor)
        ↓ ContentResolver
NotePadProvider (authority: com.google.provider.NotePad)
        ↓ SQLiteDatabase
note_pad.db  ── table: notes (_id, title, note, created, modified, category)
```

`NotePadProvider` 实现了四个抽象方法，两个关键设计：

- **UriMatcher**：区分 `/notes`（多条）与 `/notes/#`（单条），前者返回 `CURSOR_DIR`，后者返回 `CURSOR_ITEM`
- **projectionMap 白名单**：用 `setProjectionMap()` 限制可查询的列，防止调用方传非法列名导致 SQL 报错

每次 `insert` / `update` / `delete` 后都调用 `notifyChange()`，否则列表页的 Cursor 感知不到数据变化，界面会停在旧数据上。

### 4.2 数据库升级不丢数据

原版 `onUpgrade` 用 `DROP TABLE` 重建，升级即清空用户笔记。改为原地升级：

```java
@Override
public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
    if (oldVersion < 2) {
        // 只加列，不重建表，已有笔记全部保留
        db.execSQL("ALTER TABLE notes ADD COLUMN category INTEGER DEFAULT 0");
    }
}
```

两个细节：

- `ALTER TABLE ADD COLUMN` **不能加 NOT NULL**，因为已有行的该列为空会违反约束，必须给 `DEFAULT`
- 包一层 try-catch，避免「column already exists」把整个升级流程打断

### 4.3 列表绑定

用 `SimpleCursorAdapter` + `ViewBinder`，而不是自己写 Adapter：

```java
mAdapter = new SimpleCursorAdapter(this, R.layout.notes_row, cursor, FROM, TO, 0);
mAdapter.setViewBinder((view, cursor, columnIndex) -> {
    // 把 modified 的 long 值格式化成相对时间
    if (view.getId() == R.id.modified_time) {
        ...
        return true;
    }
    return false;
});
```

`ViewBinder` 负责把 `long` 时间戳转成「昨天 11:08」这类文案，其余字段仍走默认映射。

### 4.4 替换废弃的 managedQuery()

原版用 `Activity.managedQuery()`，该方法 API 34 起彻底移除。现改为 `getContentResolver().query()`，并在 `onDestroy` 里手动 `cursor.close()`，生命周期由自己管。

### 4.5 状态保持

屏幕旋转会重建 Activity，以下状态通过 `onSaveInstanceState` 保留：

| 状态 | 键名 |
|---|---|
| 搜索关键字 | `state_query` |
| 分类筛选 | `state_category` |
| 排序方式 | `state_sort_order` |

### 4.6 代码规模

| 文件 | 行数 | 职责 |
|---|---|---|
| `NotePadProvider.java` | ~330 | 数据层，CRUD + UriMatcher |
| `NotesList.java` | ~1400 | 列表页，搜索/筛选/排序/主题/长按 |
| `NoteEditor.java` | ~700 | 编辑页，保存/自动标题/分类 |
| `ThemeHelper.java` | ~150 | 四套配色定义与取色 |
| `NotePad.java` | ~200 | 契约类，URI 与列名常量 |


