目前 App 输入方案加载流程

1. 首先 App 会将全部方案不压缩打包进 IPA 的`SharedSupport`目录下;
2. App 首次运行, 将沙盒下的 `SharedSupport` 目录 copy 到 AppGroup 目录下;
3. Keyboard 启动时会同步 AppGroup 下的 `SharedSupport` 和 `Rime` 目录, 将两个目录下的内容同步到自己的沙盒目录下;
4. Rime 引擎启动加载两个目录下的内容;
5. 键盘启动完毕

有人可能会有疑问, 难道keyboard每次启动都要同步AppGroup下的目录数据么? 难道不慢么?

* 首先, keyboard 启动会检测自己沙盒目录下是否已经有 `SharedSupport` 和 `Rime` 目录, 如果有就不同步, 这就避免了每次启动都要copy文件的问题;
* 其次, 当 App 中重新部署/重置时, 会写一个让 Keyboard 强制同步 AppGroup 下目录的变量, Keyboard 每次启动时, 会读取这个变量, 看到这个变量后, 如果需要强制同步, 则会删除自己沙盒下的数据, 重新同步 AppGroup 目录数据.

当然, 重置功能会多一个步骤, 它会清空 AppGroup 下全部数据, 然后将 App 沙盒下的 `SharedSupport` 目录内容同步到 AppGroup 下, 剩下的步骤与重新部署就一样了.

输入方案上传功能, 是一个HTTP服务. 它会开放 AppGroup下的 `ShareSupport` 和 `Rime` 目录, 供用户维护. 因为最初的输入方案在 App 的沙盒下, 所以也不怕修改错了, 大不了点一个重置.

还有一个问题, 有人可能会想到, Keyboard也直接读取AppGroup下目录作为Rime的目录, 就可以不同同步文件了. 是的, 这个想法很好, 我开始也是这样想到. 然后是iOS系统限制, 扩展应用Keyboard默认只有对AppGroup目录的读权限, 没有写权限. 除非你开启完全访问权限, 才可以有写权限.

所以目前只能妥协了. 我暂时没有完美的解决方案. 如果谁有好的方案, 欢迎一起讨论.

