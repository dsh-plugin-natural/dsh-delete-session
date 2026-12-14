# dsh-delete-session

- 使用 Node.js 22 或更高版本。客户端入口为 `src/client.js`，宿主入口为 `src/index.js`，无需构建。运行 `npm test` 执行现有测试。
- DSH 0.3.0-rc.1 的 `dsh-client-ui-workspace` 在 `session-actions/context-menus.tsx` 中将归档注册为 `afterContent: true`、`order: 600`。删除操作用同一菜单的 601。旧槽位 `sidebar.workspaces.session.menu.item` 的所有项目都会出现在新版归档操作之前。
- 快捷键由 `shortcuts` 服务管理，菜单通过 `commandId` 显示实际绑定。当前会话与官方归档命令一样，取自 `sessions.list.getSnapshot().byId` 中由 `mainView` 持有的记录。
- 插件图标为根目录下的 `icon.svg`，由 `package.json` 的 `icon` 和 `files` 声明。菜单内使用宿主的主题图标。
- 插件管理页的中文名称「会话删除」取自 `locale/zh.json` 的 `meta.title`。DSH 先解析 `locale/en.json`，再读取同目录内的其他语言文件，需在 `exports` 和 `files` 中保留 `locale/*.json`。安装标识仍为 `dsh-delete-session`。
