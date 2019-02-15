背景
好的 commit message 是至关重要的，如果随意编写 log，带来的后果可小可大，但是无论大小都影响了开发的效率和回朔的难度，所以有必要进行 log 规范化检查。而检查的入口可以从 git hook 切入，而 git hook 却又有无限的遐想。

关于 git commit 问题可以参考下面几个帖子：

Augular git commit 提交规范

如何写好 Git commit log?

跑远了，我们下面先介绍下 git hook 吧。

git hook
和其它版本控制系统一样，Git 能在特定的重要动作发生时触发自定义脚本。 有两组这样的钩子：客户端的和服务器端的。 客户端钩子由诸如提交和合并这样的操作所调用，而服务器端钩子作用于诸如接收被推送的提交这样的联网操作。 你可以随心所欲地运用这些钩子。

钩子都被存储在 Git 目录下的 hooks 子目录中。 也即绝大部分项目中的 .git/hooks ，默认存在的都是示例，其名字都是以 .sample 结尾，如果你想启用它们，得先移除这个后缀。把一个正确命名且可执行的文件放入 Git 目录下的 hooks 子目录中，即可激活该钩子脚本。 这样一来，它就能被 Git 调用。

关于各种详细的 hook 类型可以参考官方文档《自定义 Git - Git 钩子》。

了解了这些 hook 钩子，你就可以真的为所欲为了，你可以用来检查消息、检查代码，可以用来触发任意流程，譬如自动规范检查等等，只能说想象空间巨大无比。

commit msg 格式自动检查实战
虽然有很多现成的 hook 可用，但是这里还是给出一个简单的例子演示下，这里实现一个提交 message 格式的简单检查，要求提交消息单行且分两部分，且有一定的字数限制（实际你可以任意 YY 规则）。

编写 commit-msg 脚本

`#!/usr/bin/env python`
`# coding=utf-8`
`#`
`# commit msg check`
`import sys`
`import re`
`import io`

`if hasattr(sys.stdout, 'buffer'):`
    `sys.stdout = io.TextIOWrapper(sys.stdout.buffer, encoding='utf-8')`

`TIPS_INFO = '''`
`不符合commit规范，提交失败（当前状态等于没做刚刚的commit操作）！`

`commit规范：`
`类型 详细消息`

`规范样例：`
`git commit -m "xxxxx xxxxxxxxxxxxx"`

`！！！！提交失败！！！！`
`'''`

`def check_commit_line1_format(msg):`
    `regOther = r'\S{5,} (.){10,100}'`
    `matchObj = re.match(regOther, msg)`
    `return matchObj`

`if __name__=="__main__":`
    `with open(sys.argv[1], 'r') as f:`
        `for line in f:`
            `if (check_commit_line1_format(line)):`
                `sys.exit(0)`
            `else:`
                `print(TIPS_INFO)`
                `sys.exit(1)`