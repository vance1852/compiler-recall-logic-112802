# 批次追踪逻辑的递归解释与失据撤回

fixtures/program.txt 是一份源码样例，fixtures/inputs.json 是对应的合成业务输入。manifest.json 记录交接时的原始字节指纹。

## 对接约定

事实数组的前两格为事实身份和谓词名，其余按声明顺序为实参。规则头与体用 <- 分隔，体内部逗号表示并列条件。complete 指站点本次事实提交齐备。已确认的独立事实能够支撑多个派生结果；changes 表示输入修订，不保证每次修订都让所有通知发生变化。notices 中最后字段是演练的实地状态，isolated 为已操作，queued 为待发。

## 检查输入

使用 Python 3.11 或更新版本，仅需标准库。运行 `python3 -m unittest -v` 核验实际目录及资料。运行 `python3 fixture_tool.py inspect` 查看源文件行数和输入项，`python3 fixture_tool.py show` 可原样显示源码。--fixtures 参数接受另一份同结构的交接目录。数字、字符、缩进及换行均保留为交接时记录的内容。
