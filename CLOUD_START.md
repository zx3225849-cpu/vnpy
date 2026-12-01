# 云端使用入口（A 股优先）

1. 在仓库首页点击 **Code → Codespaces → Create codespace on master**。GitHub 页面显示该 Codespace 的资源用量由你的账号计费；先检查账户额度和费用设置。创建后等待终端的 postCreateCommand 完成，安装的是 vn.py 的 alpha 研究依赖，可能需要几分钟。
2. 在终端运行：
   ```bash
   python -c "import vnpy; from vnpy.alpha.strategy.backtesting import BacktestingEngine; print(vnpy.__version__, BacktestingEngine.__name__)"
   ```
3. 在 VS Code 的文件树打开 `examples/alpha_research/`。先阅读 `download_data_rq.ipynb` 或 `download_data_xt.ipynb`，选定一个你有权限的数据源，获取 A 股历史数据；再打开 `research_workflow_lasso.ipynb` 或 `research_workflow_lgb.ipynb` 运行因子、训练和回测流程。部分数据源需要单独开通，不要将账号密钥提交到公开仓库。
4. 每次实验至少记录数据截止日、训练区间、未参与训练的验证区间、手续费与滑点、基准收益和最大回撤；改变参数后重新做样本外检验。A 股策略另需逐项检查 T+1、涨跌停、停牌、退市和复权数据。

## 交易接入

这个云端环境先用于研究和回测。仓库没有你的券商交易权限，也没有代你开启自动实盘。A 股交易接口要依据券商确认；XTP/TORA 等接口通常需要分别申请权限与安装适配包。MiniQMT 的 xtquant 依赖已启动并登录的客户端，不能仅凭云端 Python 代码直接下单。先在模拟账户核对订单、成交、持仓和断线重连，再由你决定是否接入真实账户。

港股和美股可在下一阶段添加独立行情源和券商接口；先不要把不同市场的交易时段、货币和费用规则混为一套回测。
