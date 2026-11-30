# AI use and evidence

## AI collaboration statement

I chose and ran the coursework exercises. My reflections come from classroom discussions and readings, and I made the subtitle choices in SceneBridge.

- **Microsoft Copilot.** I asked it to explain unfamiliar code and review examples I pasted in. I checked its explanation of the array shape against a calculation by hand. For SceneBridge I tried an invented line and changed the scene notes to see which judgements it would keep. The archived interface names Microsoft Copilot.
- **OpenAI Codex.** All task selections, analytical decisions, manual calculations, subtitle judgements and reflections are my own.  I used Codex to help debug Python and Matplotlib syntax, check reference formatting, and polish the grammar and clarity of my English drafts while keeping my own arguments and interpretations. I executed and verified every notebook output myself.

## Copilot screenshots and conversations

The screenshots are grouped by notebook, with English captions below them. Open a **Read…** panel for the archived messages. I removed my name from the two printing exchanges. The Wayback section explains repairs to the archived text, and the subtitle exchange retains the project’s working title.

### Python through poems, web archives and images

[Notebook](../functions-poetry-archives-image-arrays.ipynb)

#### Copilot conversations about printing and functions

I asked for a one-line printing example in two chats. Both replies used `print("Hello, world!")`. The second also discussed empty parentheses. I tried the line to check both explanations.

I asked again about assigning the string to a variable and whether it would make the code more secure. The reply corrected that idea and suggested a function that returns a value. I adapted it and compared what was printed with what the caller received.


<details>
<summary>Read the two original printing exchanges</summary>

<pre>Conversation 1
My prompt
Could you suggest a python code for &#x27;Hello, world!&#x27; to demonstrate the concept of printing to a complete beginner in programming? Please explain the code step-by-step highlighting any key aspects.

Copilot reply
Absolutely! A classic &quot;Hello, world!&quot; program is often the first program beginners write because it introduces the idea of displaying output on the screen.

Python Code
Python
print(&quot;Hello, world!&quot;)
Step-by-Step Explanation
1. print()
Python
print(&quot;Hello, world!&quot;)
print is a built-in Python function.
A function is a reusable piece of code that performs a specific task.
The job of print() is to display information on the screen.

Think of it as telling Python:

&quot;Please show this message to the user.&quot;

2. The Parentheses ()
Python
print(&quot;Hello, world!&quot;)
The parentheses contain the information you want print() to display.
This information is called an argument.

In this example, the argument is:

Python
&quot;Hello, world!&quot;
3. The Quotation Marks &quot;&quot;
Python
&quot;Hello, world!&quot;
The quotation marks tell Python that the text inside is a string.
A string is simply a sequence of characters (text).

Examples of strings:

Python
&quot;Hello&quot;
&quot;Python&quot;
&quot;I am learning programming!&quot;

Without the quotes, Python would think you are referring to a variable or something else.

4. What Happens When the Program Runs?

Python reads the line:

Python
print(&quot;Hello, world!&quot;)

and performs these steps:

Finds the print() function.
Takes the text &quot;Hello, world!&quot;.
Displays it on the screen.

Output:

Plain Text
Hello, world!
Beginner Experiment

Try changing the text inside the quotes:

Python
print(&quot;Hello, [REDACTED NAME]!&quot;)

Output:

Plain Text
Hello, [REDACTED NAME]!

Or:

Python
print(&quot;I am learning Python!&quot;)

Output:

Plain Text
I am learning Python!

This demonstrates that print() can display any text string you provide.

Key Concepts Learned

From this one line of code, you&#x27;ve already encountered several important programming concepts:

Function: print()
Output: displaying information to the user
String: text inside quotation marks
Syntax: the rules for writing valid Python code

These concepts form the foundation of many Python programs.

Challenge

Try writing a program with multiple print() statements:

Python
print(&quot;Hello, world!&quot;)
print(&quot;My name is [REDACTED NAME].&quot;)
print(&quot;I am learning Python.&quot;)

Output:

Plain Text
Hello, world!
My name is [REDACTED NAME].
I am learning Python.

This helps demonstrate that programs execute statements one line at a time from top to bottom.

Conversation 2
My prompt
Could you suggest a python code for &#x27;Hello, world!&#x27; to demonstrate the concept of printing to a complete beginner in programming? Please explain the code step-by-step highlighting any key aspects.

Copilot reply
Here&#x27;s a classic Python example that demonstrates printing text to the screen:

Python
print(&quot;Hello, world!&quot;)
Step-by-step explanation
1. print()

print() is a built-in Python function.

A function is a command that performs an action. In this case, print() displays information on the screen.

Python
print()

Without anything inside the parentheses, it would simply print a blank line.

2. Parentheses ()

The parentheses contain the information that you want print() to display.

Python
print(&quot;Hello, world!&quot;)

Everything inside the parentheses is passed to the function.

3. Quotation marks &quot; &quot;

The quotation marks tell Python that the text is a string (a piece of text).

Python
&quot;Hello, world!&quot;

Without the quotes, Python would think Hello and world were names of variables and would produce an error.

4. The output

When you run the program, Python displays:

Plain Text
Hello, world!

The text inside the quotes is shown exactly as written (except the quotes themselves are not displayed).

Key points for beginners
print() displays output on the screen.
Text must be placed inside quotation marks (&quot; &quot; or &#x27; &#x27;).
Parentheses contain the value you want to print.
Python executes the statement from left to right and displays the result.
Another quick example
Python
print(&quot;Welcome to Python!&quot;)

Output:

Plain Text
Welcome to Python!

The structure is always:

Python
print(&quot;Your message here&quot;)

This is often the very first program beginners write because it introduces the fundamental idea of giving instructions to a computer and seeing output appear on the screen.</pre>
</details>


<details>
<summary>Read my original Chinese prompt about variables and security</summary>

<pre>在之前的练习中，你把下面这段代码归为 SECURITY 示例：
message = &quot;Hello, world!&quot;
print(message)
请重新检查：把文字存入变量是否真的增加安全性？区分代码组织、输入验证和安全保护。给出一个简短、可运行的函数示例，说明参数、局部变量、return 与 print 的区别，并给出正常输入和错误输入的测试。不要把普通变量或输入验证描述成全面的安全保证。</pre>
</details>

#### Copilot review of the Wayback code

I restored the URL parameter in the first prompt from the Lab Book. Square brackets in the second prompt mark code terms reconstructed from the example and the adjacent reply.

I asked which lines could print after a missing key, a failed request or a browser error. The reply helped me trace `archived_snapshots → closest → url` and distinguish `KeyError` from `TypeError`. My paste ends at `except:`, so I counted the final print call in the full Lab Book example.

![Archived Copilot reply on the nested dictionary lookup, KeyError and TypeError.](copilot/wayback-transcript.png)

*The reply explains the two exceptions I catch in Task 3. A key may be missing or the value may be the wrong type for a lookup.*

Archived 17 November 2026.

<details>
<summary>Read the 3-round archived conversation</summary>

<pre>Round 1 · My prompt
import webbrowser    # import: a library that opens web pages
import requests      # import: a library that sends requests over the internet
print(&quot;Shall we hunt down an old website?&quot;)                      # print
site = input(&quot;Type a website URL: &quot;)                              # variable &lt;- typed text
era = input(&quot;Type year, month, and date, e.g., 20150613: &quot;)       # variable &lt;- typed text
url = &quot;http://archive.org/wayback/available?url=%s&amp;timestamp=%s&quot; % (site, era)  # variable &lt;- template filled with site and era
response = requests.get(url)       # variable &lt;- the archive&#x27;s reply
data = response.json()             # variable &lt;- the reply turned into nested dictionaries
try:                               # (1) try the indented lines; jump to except if any fails
    old_site = data[&quot;archived_snapshots&quot;][&quot;closest&quot;][&quot;url&quot;]     # variable &lt;- a look-up three levels deep
    print(&quot;Found this copy: &quot;, old_site)                        # print
    print(&quot;It should appear in your browser.&quot;)                  # print
    webbrowser.open(old_site)                                   # (2) action: open the page
except:                            # (3) fallback if anything above failed

请先阅读代码，不联网执行、不打开浏览器：
1. 先用一句话说明程序的输入、处理过程和输出。
2. 逐行解释，把每行对应到导入库、赋值、函数调用、打印或异常处理。
3. 数出导入的库、变量名、字符串字面量和print调用，并说明你的计数规则。
4. 区分源代码中有几个print，与成功或失败时实际执行几个print。
5. 解释data[&quot;archived_snapshots&quot;][&quot;closest&quot;][&quot;url&quot;]如何逐层查找。
6. 说明try、except和webbrowser.open分别起什么作用。

最后给我两个理解问题，让我自己解释其中的代码。

Round 1 · Copilot reply
##### 1. 一句话说明程序的输入、处理过程和输出

用户输入一个网站 URL 和日期，程序向 **Internet Archive Wayback Machine API** 发送查询请求，尝试找到该日期附近保存的网站快照，然后把找到的快照网址打印出来并在浏览器中打开；如果找不到，则打印错误提示。

#### 2. 逐行解释，并归类

我把每行对应到「导入库、赋值、函数调用、打印、异常处理」等类别。

| 代码 | 作用 | 类别 |
| --- | --- | --- |
| `import webbrowser` | 导入用于打开浏览器的库 | 导入库 |
| `import requests` | 导入发送 HTTP 请求的库 | 导入库 |
| `print(&quot;Shall we hunt down an old website?&quot;)` | 显示欢迎信息 | print调用 |
| `site = input(&quot;Type a website URL: &quot;)` | 让用户输入网址并保存到 `site` | 赋值 + 函数调用 |
| `era = input(&quot;Type year, month, and date, e.g., 20150613: &quot;)` | 让用户输入日期并保存到 `era` | 赋值 + 函数调用 |
| `url = &quot;http://archive.org/wayback/available?url=%s&amp;timestamp=%s&quot; % (site, era)` | 根据输入拼出 API 请求地址 | 赋值 |
| `response = requests.get(url)` | 向服务器发送请求 | 赋值 + 函数调用 |
| `data = response.json()` | 将服务器返回的 JSON 转为 Python 字典 | 赋值 + 函数调用 |
| `try:` | 开始尝试执行下面的代码 | 异常处理 |
| `old_site = data[&quot;archived_snapshots&quot;][&quot;closest&quot;][&quot;url&quot;]` | 从嵌套字典中取出快照网址 | 赋值 |
| `print(&quot;Found this copy: &quot;, old_site)` | 显示找到的快照网址 | print调用 |
| `print(&quot;It should appear in your browser.&quot;)` | 提示即将打开浏览器 | print调用 |
| `webbrowser.open(old_site)` | 在浏览器中打开网页 | 函数调用 |
| `except:` | 如果 try 中出错就执行下面内容 | 异常处理 |
| `print(&quot;Sorry, could not find the site.&quot;)` | 提示没有找到快照 | print调用 |

#### 3. 数一数：库、变量、字符串字面量、print调用

##### （1）导入的库

Python

import webbrowser

import requests

共 **2 个库**：

- `webbrowser`

- `requests`

##### （2）变量名

按“赋值号左边出现过的变量名”统计。

Python

site

era

url

response

data

old_site

共 **6 个变量名**。

计数规则：

- 相同变量重复使用只算一次。

- 不把 `webbrowser`、`requests` 算作变量，因为它们是导入的模块名。

- 不把 `input`、`print` 算变量，它们是函数。

##### （3）字符串字面量（string literal）

直接写在引号里的内容都算字符串字面量。

Python

&quot;Shall we hunt down an old website?&quot;

&quot;Type a website URL: &quot;

&quot;Type year, month, and date, e.g., 20150613: &quot;

&quot;http://archive.org/wayback/available?url=%s&amp;timestamp=%s&quot;

&quot;archived_snapshots&quot;

&quot;closest&quot;

&quot;url&quot;

&quot;Found this copy: &quot;

&quot;It should appear in your browser.&quot;

&quot;Sorry, could not find the site.&quot;

共 **10 个字符串字面量**。

计数规则：

- 即使 `&quot;url&quot;` 是字典键，它仍然是字符串字面量。

- 相同内容若出现多次通常按“出现次数”统计；这里每个只出现一次。

##### （4）print 调用

源代码中的 print：

Python

print(&quot;Shall we hunt down an old website?&quot;)

print(&quot;Found this copy: &quot;, old_site)

print(&quot;It should appear in your browser.&quot;)

print(&quot;Sorry, could not find the site.&quot;)

共 **4 个 print 调用**。

#### 4. 源代码里有几个 print？实际会执行几个？

##### 源代码中

共有：

Python

4 个 print

##### 成功找到快照时

执行的是：

Python

print(&quot;Shall we hunt down an old website?&quot;)

print(&quot;Found this copy: &quot;, old_site)

print(&quot;It should appear in your browser.&quot;)

实际执行：

Plain Text

3 个 print

因为不会进入 `except`。

##### 找不到快照或发生错误时

执行的是：

Python

print(&quot;Shall we hunt down an old website?&quot;)

print(&quot;Sorry, could not find the site.&quot;)

实际执行：

Plain Text

2 个 print

因为 try 中发生异常后，后面的两条 print 不再执行，而是直接跳到 except。

#### 5. `data[&quot;archived_snapshots&quot;][&quot;closest&quot;][&quot;url&quot;]` 如何逐层查找

假设 `data` 长这样：

Python

data = {

    &quot;archived_snapshots&quot;: {

        &quot;closest&quot;: {

            &quot;url&quot;: &quot;https://web.archive.org/...&quot;

        }

    }

}

程序按三步查找。

##### 第一步

Python

data[&quot;archived_snapshots&quot;]

得到：

Python

{

    &quot;closest&quot;: {

        &quot;url&quot;: &quot;https://web.archive.org/...&quot;

    }

}

##### 第二步

继续取：

Python

data[&quot;archived_snapshots&quot;][&quot;closest&quot;]

得到：

Python

{

    &quot;url&quot;: &quot;https://web.archive.org/...&quot;

}

##### 第三步

继续取：

Python

data[&quot;archived_snapshots&quot;][&quot;closest&quot;][&quot;url&quot;]

得到：

Python

&quot;https://web.archive.org/...&quot;

最终这个字符串被保存到：

Python

old_site

相当于：

Python

old_site = &quot;https://web.archive.org/...&quot;

#### 6. try、except 和 webbrowser.open 的作用

##### try

Python

try:

    ...

表示：

先尝试执行这里面的代码。

例如：

Python

old_site = data[&quot;archived_snapshots&quot;][&quot;closest&quot;][&quot;url&quot;]

如果字典中缺少某一级键，就可能出错。

##### except

Python

except:

表示：

如果 try 中任何一句抛出异常，就跳到这里执行。

例如：

Python

data[&quot;archived_snapshots&quot;][&quot;closest&quot;]

不存在时可能产生错误：

Python

KeyError

程序不会直接崩溃，而会执行：

Python

print(&quot;Sorry, could not find the site.&quot;)

##### webbrowser.open

Python

webbrowser.open(old_site)

作用：

让系统默认浏览器打开指定网址。

例如：

Python

webbrowser.open(

    &quot;https://web.archive.org/web/20150613/http://example.com&quot;

)

浏览器会尝试访问该页面。

#### 两个理解问题

##### 问题 1

假设用户输入：

Plain Text

site = &quot;example.com&quot;

era = &quot;20150613&quot;

那么变量 `url` 最终会保存什么字符串？

提示：把 `%s` 替换成用户输入。

##### 问题 2

如果服务器返回的数据为：

Python

data = {

    &quot;archived_snapshots&quot;: {}

}

那么执行下面这行代码时：

Python

old_site = data[&quot;archived_snapshots&quot;][&quot;closest&quot;][&quot;url&quot;]

程序会进入 `try` 还是 `except`？

请说明是哪一级查找失败了，以及为什么后面的 `print(&quot;Found this copy: &quot;, old_site)` 不会执行。

Round 2 · My prompt
The central line digs through the archive&#x27;s reply. I separated it into a function and tested it on two replies shaped like the archive&#x27;s (the address in  is an invented example, not a live result).
Python code
def find_snapshot(data):
    &quot;&quot;&quot;Return the archived address, or None if the reply contains no snapshot.&quot;&quot;&quot;
    try:
        return data[&quot;archived_snapshots&quot;][&quot;closest&quot;][&quot;url&quot;]
    except (KeyError, TypeError):
        return None

found = {&quot;archived_snapshots&quot;: {&quot;closest&quot;: {&quot;url&quot;: &quot;http://web.archive.org/web/20150613000000/http://example.com/&quot;}}}
missing = {&quot;archived_snapshots&quot;: {}}

print(&quot;Found:&quot;, find_snapshot(found))

Found: http://web.archive.org/web/20150613000000/http://example.com/
Missing: None

Step 3: discuss the code critically (Lab Book p. 22)
The scope of [try] matters. In the course example, [requests.get(url)] and [response.json()] run **before** [try], so connection failures and invalid JSON are not caught by its bare [except]. That handler covers the dictionary lookup, printing and browser call inside the indented block, reporting every caught failure as “could not find the site”. The message therefore does not reliably identify the cause.
The extracted [find_snapshot()] function catches only [KeyError] and [TypeError] while looking up the snapshot. Its saved output tests two synthetic replies, not a live archive search. A future network version would validate dates, use encoded request parameters and a timeout, and handle request and decoding errors separately. For archive users, a failed query is not proof that a historical record never existed.

Round 2 · Copilot reply
你的 Step 3 讨论整体上是准确的，而且已经触及了异常处理分析中最重要的问题之一：**异常处理范围（scope of try）决定了哪些错误会被捕获、哪些不会。**

下面我按几个方面进行点评。

#### 1. 关于 `try` 范围的分析

你写道：

`requests.get(url)` and `response.json()` run before `try`, so connection failures and invalid JSON are not caught.

这个判断是正确的。

原程序实际上是：

Python

response = requests.get(url)

data = response.json()

 

try:

    old_site = data[&quot;archived_snapshots&quot;][&quot;closest&quot;][&quot;url&quot;]

    ...

except:

    ...

因此可能出现两类错误：

##### try 之前发生

例如：

Python

response = requests.get(url)

可能产生：

Python

requests.exceptions.ConnectionError

requests.exceptions.Timeout

或者：

Python

data = response.json()

可能产生：

Python

JSONDecodeError

这些异常发生时，程序甚至还没进入 `try`。

所以：

Python

except:

    print(&quot;Sorry, could not find the site.&quot;)

根本没有机会执行。

你的分析正确指出了这一点。

#### 2. 关于错误信息的可靠性

你写道：

reporting every caught failure as “could not find the site”. The message therefore does not reliably identify the cause.

这也是一个很好的批判点。

例如下面几种情况：

##### 情况 A：确实没有快照

Python

{

    &quot;archived_snapshots&quot;: {}

}

##### 情况 B：返回结构改变

Python

{

    &quot;snapshot_data&quot;: {}

}

##### 情况 C：`data` 根本不是字典

Python

None

##### 情况 D：浏览器打开失败

Python

webbrowser.open(old_site)

抛出异常。

对于用户来说，最终看到的可能都是：

Plain Text

Sorry, could not find the site.

但实际上原因完全不同。

所以你的结论：

does not reliably identify the cause

是合理的。

#### 3. 为什么你的 `find_snapshot()` 更精确

你的版本：

Python

try:

    return data[&quot;archived_snapshots&quot;][&quot;closest&quot;][&quot;url&quot;]

except (KeyError, TypeError):

    return None

比原课程代码更好。

原因是它只处理预期的错误：

##### KeyError

例如：

Python

{&quot;archived_snapshots&quot;: {}}

查找：

Python

[&quot;closest&quot;]

失败。

##### TypeError

例如：

Python

data = None

那么：

Python

data[&quot;archived_snapshots&quot;]

会产生：

Python

TypeError

因为 `None` 不能用字符串索引。

这种写法体现了一个重要原则：

Catch only the exceptions you expect.

不要为了方便写：

Python

except:

因为它会隐藏很多不相关的问题。

#### 4. 你的测试是否证明函数正确？

你写道：

Its saved output tests two synthetic replies, not a live archive search.

这是一个很好的限定（limitation）。

你的测试覆盖了：

##### 有快照

Python

found

返回：

Python

url字符串

##### 无快照

Python

missing

返回：

Python

None

但还有一些情况没测试：

##### 情况 1

Python

None

Python

find_snapshot(None)

##### 情况 2

Python

{&quot;archived_snapshots&quot;: None}

##### 情况 3

Python

{}

##### 情况 4

Python

{&quot;archived_snapshots&quot;: {&quot;closest&quot;: {}}}

这些边界情况（edge cases）也可以纳入测试。

#### 5. 关于“失败不等于不存在”的结论

你最后一句：

For archive users, a failed query is not proof that a historical record never existed.

这是一个很好的批判性评价。

因为查询失败可能来自很多原因：

- 网络故障

- API故障

- 输入日期格式错误

- 请求超时

- JSON解析失败

- API结构变化

- 该日期附近没有可返回的数据

因此：

Plain Text

No result

并不一定意味着：

Plain Text

No historical record exists

这是分析程序输出时很重要的区分：

“程序没找到” 与 “对象不存在” 不是同一个命题。

#### 对你的 Step 3 的总体评价

如果这是实验报告（Lab Book）中的“critical discussion”部分，我会评价为：

**优点**

- 准确指出 `try` 覆盖范围。

- 识别了裸 `except:` 的缺点。

- 区分了网络错误与查找错误。

- 说明了测试数据是 synthetic data。

- 提出了具体改进方向。

- 没有把失败结果过度解释为“不存在”。

**还可以加强的地方**

- 明确说明 `bare except:` 还会捕获许多意料之外的异常。

- 举出 `KeyError` 与 `TypeError` 的具体例子。

- 讨论返回 `None` 的设计选择（为什么不用抛异常）。

- 增加几个边界测试案例来证明函数行为。

两个检查理解的问题：

##### 问题 1

如果执行：

Python

find_snapshot(

    {&quot;archived_snapshots&quot;: {&quot;closest&quot;: {}}}

)

那么函数最终返回什么？

请指出是哪一个字典键查找失败，并说明产生的是哪类异常。

##### 问题 2

假设把函数改成：

Python

def find_snapshot(data):

    try:

        return data[&quot;archived_snapshots&quot;][&quot;closest&quot;][&quot;url&quot;]

    except:

        return None

与当前版本相比：

Python

except (KeyError, TypeError):

它会额外隐藏哪些类型的程序错误？为什么这可能让调试变得更困难？

Round 3 · My prompt
请重新检查异常处理的范围：
requests.get(url)和response.json()都在try之前。如果网络失败、返回的内容不是合法JSON、找不到closest，或者浏览器调用失败，分别会发生什么？

然后把“从回复字典中取得存档URL”的操作提取为一个小函数，只用两个模拟回复测试：
- 存在archived_snapshots → closest → url；
- archived_snapshots为空。

不要访问真实网站。说明模拟测试验证了什么，以及为什么“没有找到存档”不能直接证明历史网页从未存在。

Round 3 · Copilot reply
#### 1. 重新检查异常处理的范围

原程序结构是：

Python

response = requests.get(url)

data = response.json()

 

try:

    old_site = data[&quot;archived_snapshots&quot;][&quot;closest&quot;][&quot;url&quot;]

    print(&quot;Found this copy: &quot;, old_site)

    print(&quot;It should appear in your browser.&quot;)

    webbrowser.open(old_site)

except:

    print(&quot;Sorry, could not find the site.&quot;)

关键点是：

`try` 只包围了字典查找、后面的两个 `print` 和 `webbrowser.open()`，并没有包围 `requests.get()` 或 `response.json()`。

因此不同错误会有不同结果。

| 情况 | 发生位置 | 是否被 `except` 捕获 |
| --- | --- | --- |
| 网络连接失败 | `requests.get(url)` | ❌ 不会 |
| 返回内容不是合法 JSON | `response.json()` | ❌ 不会 |
| 找不到 `&quot;closest&quot;` 键 | `data[&quot;archived_snapshots&quot;][&quot;closest&quot;][&quot;url&quot;]` | ✅ 会 |
| 浏览器调用失败 | `webbrowser.open(old_site)` | ✅ 会 |

##### 情况 1：网络失败

例如：

Python

response = requests.get(url)

产生连接错误。

程序甚至还没进入：

Python

try:

因此：

Python

except:

    print(&quot;Sorry, could not find the site.&quot;)

不会运行。

程序会因为未处理异常而停止。

##### 情况 2：返回内容不是合法 JSON

例如：

Python

data = response.json()

无法解析服务器回复。

同样发生在 `try` 之前。

因此也不会执行：

Python

print(&quot;Sorry, could not find the site.&quot;)

程序直接报错结束。

##### 情况 3：找不到 `&quot;closest&quot;`

例如：

Python

data = {

    &quot;archived_snapshots&quot;: {}

}

执行：

Python

data[&quot;archived_snapshots&quot;][&quot;closest&quot;]

时失败。

此错误发生在 `try` 内部。

程序跳转到：

Python

except:

    print(&quot;Sorry, could not find the site.&quot;)

用户看到：

Plain Text

Sorry, could not find the site.

##### 情况 4：浏览器调用失败

例如：

Python

webbrowser.open(old_site)

抛出异常。

因为这一行也位于 `try` 内部：

Python

try:

    ...

    webbrowser.open(old_site)

所以仍然会进入：

Python

except:

并输出：

Plain Text

Sorry, could not find the site.

这说明该消息并不一定表示“没有存档”。

也可能表示：

- 浏览器打不开；

- 字典结构变化；

- 其他被捕获的异常。

#### 2. 将“取得存档 URL”提取成小函数

只测试两个模拟回复，不访问真实网站。

Python

def find_snapshot(data):

    &quot;&quot;&quot;Return archived URL or None.&quot;&quot;&quot;

    try:

        return data[&quot;archived_snapshots&quot;][&quot;closest&quot;][&quot;url&quot;]

    except (KeyError, TypeError):

        return None

 

 

# 模拟回复 1：找到快照

found = {

    &quot;archived_snapshots&quot;: {

        &quot;closest&quot;: {

            &quot;url&quot;: &quot;http://web.archive.org/web/20150613000000/http://example.com/&quot;

        }

    }

}

 

# 模拟回复 2：没有快照

missing = {

    &quot;archived_snapshots&quot;: {}

}

 

print(&quot;Found:&quot;, find_snapshot(found))

print(&quot;Missing:&quot;, find_snapshot(missing))

输出：

Plain Text

Found: http://web.archive.org/web/20150613000000/http://example.com/

Missing: None

#### 3. 模拟测试验证了什么

这个测试验证了函数对两种典型字典结构的行为。

##### 测试 1：快照存在

输入：

Python

{

    &quot;archived_snapshots&quot;: {

        &quot;closest&quot;: {

            &quot;url&quot;: &quot;...&quot;

        }

    }

}

验证：

Python

find_snapshot(...)

能够正确沿着：

Python

archived_snapshots

    ↓

closest

    ↓

url

取得最终网址字符串。

结果：

Python

返回 URL

##### 测试 2：没有快照

输入：

Python

{

    &quot;archived_snapshots&quot;: {}

}

验证：

当缺少：

Python

&quot;closest&quot;

时，函数不会崩溃。

结果：

Python

返回 None

#### 4. 为什么“没有找到存档”不能证明历史网页从未存在

即使程序得到：

Python

None

也只能说明：

本次查询没有取得可用的存档 URL。

它不能证明：

这个网页历史上从未存在。

原因可能很多，例如：

##### 原因 1：查询日期没有对应快照

网页可能存在过，但：

Plain Text

2015-06-13

附近没有存档。

##### 原因 2：查询参数错误

例如：

Plain Text

日期格式错误

网址拼写错误

都会导致查不到结果。

##### 原因 3：API 返回结构改变

如果服务器以后改成：

Python

{

    &quot;snapshots&quot;: ...

}

原来的代码就找不到：

Python

&quot;archived_snapshots&quot;

##### 原因 4：请求过程失败

真实网络程序中还可能出现：

- 网络超时

- DNS 问题

- 服务器故障

- JSON 解析失败

这些问题都可能导致查询失败，而不是网页不存在。

##### 更准确的结论

不应该说：

“没有找到存档，因此历史网页不存在。”

而应该说：

“本次查询没有获得存档 URL；根据这个结果，无法证明该网页从未存在。”</pre>
</details>

### From housing prices to handwritten digits

[Notebook](../housing-regression-and-digit-recognition.ipynb)

#### Copilot conversations about the housing pipeline and the shape bug

I pasted the imports and the split to ask about the income brackets and preprocessing. Copilot pointed out that the fitting step lay outside the excerpt. In the notebook I checked that the pipeline goes to `cross_val_score`. The income bracket is a sampling aid and the target is the answer the model must predict.

Five predictions had given me 25 errors. Copilot drew the axes and suggested using a vector. I compared the function with my hand calculation for `[2, 4, 6]` and `[3, 5, 4]`, then tried invalid inputs.



<details>
<summary>Read my original Chinese broadcasting prompt from the earlier exchange</summary>

<pre>我们的房价回归练习曾把形状为 (5, 1) 的预测值与形状为 (5,) 的真实值相减，意外得到 (5, 5) 的误差矩阵。请解释 NumPy 广播为什么导致这个问题。设计一个简短的 regression_metrics(y_true, y_pred) 函数，明确输入形状约定，返回 MAE 和 RMSE，并拒绝空输入、长度不一致及 NaN/无穷值。可以允许单列数组，但不要把任意多列矩阵直接展平。请提供可手算的小例子和失败测试，解释这些指标的单位。</pre>
</details>

Archived 17 November 2026.

<details>
<summary>Read the 2-round archived conversation</summary>

<pre>Round 1 · My prompt
load_housing_data():
    csv_path **=** Path(&quot;datasets/housing/housing.csv&quot;)
    tarball_path **=** Path(&quot;datasets/housing.tgz&quot;)
    **if** **not** csv_path**.**is_file():
        tarball_path**.**parent**.**mkdir(parents**=True**, exist_ok**=True**)
        **if** **not** tarball_path**.**is_file():
            urllib**.**request**.**urlretrieve(&quot;https://github.com/ageron/data/raw/main/housing.tgz&quot;, tarball_path)
        **with** tarfile**.**open(tarball_path) **as** archive:
            member **=** archive**.**getmember(&quot;housing/housing.csv&quot;)
            **if** **not** member**.**isfile():
                **raise** ValueError(&quot;Housing CSV is not a regular file&quot;)
            csv_path**.**parent**.**mkdir(parents**=True**, exist_ok**=True**)
            **with** archive**.**extractfile(member) **as** source, csv_path**.**open(&quot;wb&quot;) **as** target:
                shutil**.**copyfileobj(source, target)
    **return** pd**.**read_csv(csv_path)

housing **=** load_housing_data()
**import** numpy **as** np
**import** pandas **as** pd

housing[&quot;income_cat&quot;] **=** pd**.**cut(housing[&quot;median_income&quot;],
                               bins**=**[0., 1.5, 3.0, 4.5, 6., np**.**inf],
                               labels**=**[1, 2, 3, 4, 5])

**from** sklearn.model_selection **import** train_test_split

tratio **=** 0.2 *#to get 20% for testing and 80% for training*

strat_train_set, strat_test_set **=** train_test_split(housing, test_size**=**tratio, stratify**=**housing[&quot;income_cat&quot;], random_state**=**42)

**import** numpy **as** np
**from** sklearn.impute **import** SimpleImputer
**from** sklearn.preprocessing **import** StandardScaler
**from** sklearn.linear_model **import** LinearRegression

housing_labels **=** strat_train_set[&quot;median_house_value&quot;]**.**copy()
housing_raw_numeric **=** strat_train_set**.**drop(columns**=**[&quot;median_house_value&quot;, &quot;income_cat&quot;, &quot;ocean_proximity&quot;])
print(&quot;Training/test rows:&quot;, len(strat_train_set), len(strat_test_set))
print(&quot;Missing training values:&quot;, housing_raw_numeric**.**isna()**.**sum()**.**to_dict())
请按以下顺序解释我的代码：
1. 每一行数据代表什么？特征和预测目标分别是什么？为什么这是回归而不是分类？
2. 为什么按 income_cat 分层划分训练集和测试集？为什么 income_cat 和目标列不能继续作为预测特征？
3. SimpleImputer、StandardScaler 和 LinearRegression 分别做什么？
4. Pipeline 如何保证每个交叉验证训练折独立拟合预处理？请对照实际代码检查。
5. 交叉验证 RMSE 与最终测试 RMSE 分别回答什么问题？

Round 1 · Copilot reply
当然。你这段代码的整体目标是：**用 California Housing 数据中的地区特征预测 `median_house_value`（房价中位数）**。你目前已经完成了数据读取、分层训练/测试集划分，以及为数值预处理做准备；但有一个重要点：**你贴出的实际代码还没有真正建立或运行 `SimpleImputer → StandardScaler → LinearRegression` 的 Pipeline，也没有执行交叉验证。**

#### 1. 每一行是什么？特征、目标是什么？为什么是回归？

##### 每一行数据代表什么？

这里的一行**不是一栋房子**。

California Housing 数据中，每一行表示一个**小型地理区域（district/block group）**的汇总信息。例如一行可能包含：

- `longitude`：经度

- `latitude`：纬度

- `housing_median_age`：该地区住房年龄中位数

- `total_rooms`：房间总数

- `total_bedrooms`：卧室总数

- `population`：人口

- `households`：家庭户数

- `median_income`：收入中位数

- `ocean_proximity`：距离海洋的位置类别

- `median_house_value`：该地区房价中位数

所以模型实际上在问：

**“已知一个地区的人口、收入、位置、住房等特征，我们能否预测这个地区的房价中位数？”**

##### 预测目标

你的代码明确指定了：

Python

housing_labels = strat_train_set[&quot;median_house_value&quot;].copy()

因此：

`y=\text{median\_house\_value}`

即 **`median_house_value` 是预测目标（label/target）**。

随后：

Python

housing_raw_numeric = strat_train_set.drop(

    columns=[&quot;median_house_value&quot;, &quot;income_cat&quot;, &quot;ocean_proximity&quot;]

)

留下的数值预测特征是：

Plain Text

longitude

latitude

housing_median_age

total_rooms

total_bedrooms

population

households

median_income

注意，你暂时也排除了 `ocean_proximity`，因为它是类别变量，不能直接送入这里的纯数值处理流程。之后通常可以使用 `OneHotEncoder` 处理它，而不是永久丢掉。

##### 为什么这是回归而不是分类？

关键不是用了什么算法，而是 **`y` 的类型**。

你的目标是：

Plain Text

median_house_value = 452600

                     358500

                     175000

                     ...

你要预测的是连续数值，所以这是**回归（regression）**。

如果问题改成：

Plain Text

cheap

medium

expensive

或者：

Plain Text

房价 &gt; $300,000 ?  Yes / No

才属于**分类（classification）**。

### 2. 为什么按照 `income_cat` 分层？为什么不能把它和目标继续作为特征？

你首先做了：

Python

housing[&quot;income_cat&quot;] = pd.cut(

    housing[&quot;median_income&quot;],

    bins=[0., 1.5, 3.0, 4.5, 6., np.inf],

    labels=[1, 2, 3, 4, 5]

)

也就是把连续的 `median_income` 临时分成 5 组。

然后：

Python

train_test_split(

    housing,

    test_size=0.2,

    stratify=housing[&quot;income_cat&quot;],

    random_state=42

)

#### 为什么要分层？

普通随机划分虽然大体随机，但可能产生：

训练集和测试集的收入分布不完全一致。

特别是某些收入段样本比较少时，问题会更明显。

使用：

Python

stratify=housing[&quot;income_cat&quot;]

相当于告诉 scikit-learn：

**“划分 80%/20% 时，请尽量让两个集合保持相似的收入类别比例。”**

比如原始数据假设是：

| income_cat | 全数据 | train | test |
| --- | --- | --- | --- |
| 1 | 5% | ≈5% | ≈5% |
| 2 | 30% | ≈30% | ≈30% |
| 3 | 35% | ≈35% | ≈35% |
| 4 | 20% | ≈20% | ≈20% |
| 5 | 10% | ≈10% | ≈10% |

这样测试集会更有代表性。

之所以选收入做分层依据，是因为 `median_income` 与房价之间通常有很强的关系。因此，希望各种收入水平都充分出现在训练集和测试集中。

#### 为什么 `income_cat` 之后要删除？

因为：

Python

income_cat

不是原始数据中的独立信息。

它完全由：

Python

median_income

人工计算出来：

`income\_cat=f(median\_income)`

而你的预测变量中已经保留了：

Python

median_income

所以 `income_cat` 的主要目的只是**帮助抽样**，完成任务以后通常删除：

Python

drop(columns=[&quot;income_cat&quot;])

否则只是把同一信息用粗化后的形式再告诉模型一次。

严格说，**它并不是像目标泄漏一样“绝对不能”作为特征**。更准确的表述是：

它是为分层抽样人为生成的辅助列，而且其信息已经包含在 `median_income` 中，所以没有必要继续作为预测变量。

#### 为什么 `median_house_value` 必须删除？

这个更加重要。

你已经：

Python

housing_labels = strat_train_set[&quot;median_house_value&quot;].copy()

所以 `median_house_value` 是答案 `y`。

如果然后又让它出现在 `X`：

Plain Text

X contains median_house_value

↓

model predicts median_house_value

相当于：

**考试的时候把正确答案放进题目里。**

这是典型的 **target leakage（目标泄漏）**。

因此你正确地写了：

Python

housing_raw_numeric = strat_train_set.drop(

    columns=[&quot;median_house_value&quot;, ...]

)

### 3. `SimpleImputer`、`StandardScaler`、`LinearRegression` 分别做什么？

可以把整个流程理解为：

`原始数据
\rightarrow 缺失值处理
\rightarrow 尺度标准化
\rightarrow 线性回归
\rightarrow 房价预测`

##### ① `SimpleImputer`

你导入：

Python

from sklearn.impute import SimpleImputer

而且你已经在检查：

Python

housing_raw_numeric.isna().sum().to_dict()

这个数据里可能存在缺失的数值。

例如：

Plain Text

total_bedrooms

100

NaN

230

150

...

很多 sklearn 模型不能直接处理 `NaN`。

一种典型设置是：

Python

SimpleImputer(strategy=&quot;median&quot;)

它会从**训练数据**计算某一列的中位数，然后用这个值填补缺失值。

例如：

Plain Text

100

NaN       → 150

200

150

重要的是：

imputer 的填充值应该从训练数据学习，而不是从测试数据学习。

##### ② `StandardScaler`

Python

from sklearn.preprocessing import StandardScaler

不同特征的数量级差很多，例如：

Plain Text

longitude     ≈ -120

median_income ≈ 3

population    ≈ 1,500

total_rooms   ≈ 2,500

`StandardScaler` 大致做：

`z=\frac{x-\mu}{\sigma}`

也就是：

Plain Text

原始值 → 减去训练集均值 → 除以训练集标准差

这样多数特征会处于类似的尺度。

对于普通最小二乘 `LinearRegression`，缩放通常**不会像对正则化模型或基于距离的模型那样决定模型质量**，但是它仍然能让不同特征的尺度更加规范，对后续换成 Ridge、Lasso 等算法也更方便。

##### ③ `LinearRegression`

Python

from sklearn.linear_model import LinearRegression

这是最终的预测模型。

它大致学习：

`\hat y =
\beta_0+
\beta_1x_1+
\beta_2x_2+
\cdots+
\beta_px_p`

例如概念上可以理解成：

`\widehat{房价}
=
\beta_0
+\beta_1(收入)
+\beta_2(纬度)
+\beta_3(人口)
+\cdots`

训练阶段寻找合适的 `\beta` 系数，让预测房价和真实房价的误差尽可能小。

### 4. Pipeline 如何保证每个交叉验证训练折独立拟合？与你的实际代码对照

这是你当前代码中**最需要注意的一点**。

你目前仅仅：

Python

from sklearn.impute import SimpleImputer

from sklearn.preprocessing import StandardScaler

from sklearn.linear_model import LinearRegression

也就是说，你只是**导入**了三个类。

你还没有贴出：

Python

Pipeline(...)

也没有：

Python

cross_val_score(...)

因此，就你目前给出的代码而言：

**还不能说 Pipeline 已经保证了 CV 内无数据泄漏，因为 Pipeline 还没有实际建立。**

正确结构应该类似：

Python

from sklearn.pipeline import Pipeline

 

model = Pipeline([

    (&quot;imputer&quot;, SimpleImputer(strategy=&quot;median&quot;)),

    (&quot;scaler&quot;, StandardScaler()),

    (&quot;regressor&quot;, LinearRegression())

])

然后进行交叉验证，例如：

Python

from sklearn.model_selection import cross_val_score

 

scores = cross_val_score(

    model,

    housing_raw_numeric,

    housing_labels,

    scoring=&quot;neg_root_mean_squared_error&quot;,

    cv=5

)

 

rmse_scores = -scores

#### Pipeline 为什么重要？

假设 5-fold CV。

每一次会有：

Plain Text

4 folds → 当前训练数据

1 fold  → 当前验证数据

Pipeline 会在**当前训练的 4 folds** 上运行：

Python

imputer.fit(...)

scaler.fit(...)

regressor.fit(...)

而当前验证 fold 只进行：

Python

imputer.transform(...)

scaler.transform(...)

regressor.predict(...)

因此，验证 fold 的数据：

- 不参与计算填补用的 median

- 不参与计算 scaler 的 mean

- 不参与计算 scaler 的 standard deviation

- 不参与拟合 regression coefficients

下一轮 CV 又重新 `fit` 一套新的 Pipeline。

这就是所谓：

**每个 CV 训练折独立拟合 preprocessing。**

#### 一个常见的错误

不要在 CV 之前这么做：

Python

X_imputed = imputer.fit_transform(housing_raw_numeric)

X_scaled = scaler.fit_transform(X_imputed)

 

cross_val_score(model, X_scaled, housing_labels, cv=5)

因为这样 scaler 和 imputer 在 CV 开始之前已经看过了**所有训练数据**，包括之后充当 validation fold 的数据。

这形成了 preprocessing leakage。

Pipeline 正是避免这个问题的标准方法：

Python

Pipeline([

    (&quot;imputer&quot;, ...),

    (&quot;scaler&quot;, ...),

    (&quot;regressor&quot;, ...)

])

然后**把整个 Pipeline 交给 `cross_val_score`**。

### 5. CV RMSE 和最终测试 RMSE 分别回答什么？

RMSE 是：

`RMSE=
\sqrt{
\frac{1}{n}
\sum_{i=1}^{n}
(y_i-\hat y_i)^2
}`

因为最后开了平方根，所以它和目标变量具有相同单位。本例中，可以把 RMSE 理解为：

**模型预测地区房价中位数时，典型的预测误差大约是多少美元。**

#### Cross-validation RMSE

CV 只应该发生在：

Plain Text

strat_train_set

里面。

例如 5-fold：

Plain Text

Training set

 ├─ fold 1

 ├─ fold 2

 ├─ fold 3

 ├─ fold 4

 └─ fold 5

轮流用其中一个 fold 做验证集。

它主要回答：

**“这个建模方法在没有用于当前拟合的数据上，表现是否稳定？预计泛化误差大约是多少？”**

你不仅应该看 CV RMSE 的平均值，也可以看波动：

Python

rmse_scores.mean()

rmse_scores.std()

如果不同 folds 差别很大，说明模型性能不稳定。

CV 可以用于：

- 比较算法

- 选择 preprocessing

- 调超参数

- 判断模型稳定性

#### 最终 test RMSE

等模型设计完成后：

Python

strat_test_set

才应该首次用于最终评估。

它回答的问题更加严格：

**“我已经完成模型选择，现在面对一批从未参与建模决策的数据，最终模型实际表现怎么样？”**

因此应尽量保持：

Plain Text

Train

  ↓

CV

  ↓

模型选择 / preprocessing 决策

  ↓

最终确定模型

  ↓

Test ← 最后才看

如果反复根据 test RMSE 修改模型，那么 test set 实际上慢慢变成了 validation set，最终 test RMSE 就会过于乐观。

### 6. 给艺术与人文学科读者的实际例子，以及数据局限

##### 实际例子：研究社区的可负担性与空间不平等

对艺术与人文学科读者，可以把任务描述成：

假设一位研究城市文化与社区变迁的学者想了解 California 不同地区的住房可负担性。研究者拥有每个地区的大致位置、居民收入、住房数量、人口规模以及住房年龄等信息，希望估算当地典型住房价格。

这比说“我们训练一个多元线性回归”更直观。

例如，可以研究：

**收入和地理位置相似的两个社区，预测房价为何仍存在差异？**

然后进一步把模型结果与城市史、社区身份、交通基础设施、地方政策或 gentrification 等社会文化问题联系起来。

机器学习在这里不是解释全部社会现象，而是提供一个**量化比较的起点**。

##### 当前数据的一个重要局限

一个非常适合人文学科讨论的局限是：

**数据把复杂的社区压缩成了一组数字。**

例如：

Plain Text

median_income

population

longitude

latitude

housing_median_age

并不能完整表示一个地区的：

- 社区文化和历史

- 公共交通质量

- 学校与公共服务

- 历史性的住房歧视

- gentrification

- 犯罪认知与媒体形象

- 建筑文化价值

- 社区关系

- 居民对“家”和“地方”的体验

因此，即使模型预测得不错，也不能得出：

“这些数值变量就是造成房价变化的原因。”

**预测关系不等于因果关系。**

#### 把你整个实验串起来

你的代码逻辑最终应该形成：

Plain Text

California Housing

        ↓

建立 income_cat

        ↓

按 income_cat 分层

   ┌────────────┐

   ↓            ↓

80% Train     20% Test

   ↓            │

去掉 target     │

和 income_cat   │

   ↓            │

Pipeline        │

Imputer         │

   ↓            │

Scaler          │

   ↓            │

LinearRegression│

   ↓            │

Cross-validation│

RMSE            │

   ↓            │

确定模型         │

   └──────────→ 最终 Test RMSE

##### 最值得修正的一点

如果这是作业或报告，我建议不要写 **“我的 Pipeline 已经防止数据泄漏”**，因为你当前提供的代码实际上还没有 Pipeline。

准确的说法是：

**当前代码已经正确完成了分层 train/test split，并将目标变量从预测特征中移除。但还需要把 `SimpleImputer`、`StandardScaler` 和 `LinearRegression` 放进同一个 `Pipeline`，再将整个 Pipeline 传入交叉验证，才能保证 imputer 和 scaler 在每一个 CV training fold 上独立拟合。**

这也是第 4 问最核心的检查结论。

Round 2 · My prompt
请用一个小例子解释：为什么形状为 (5,1) 的预测数组减去形状为 (5,) 的真实值，会得到 (5,5)，而不是五个配对误差？

先展示数组形状和配对关系，再检查我 notebook 中的 regression_metrics 函数。用 y_true=[2,4,6]、y_pred=[3,5,4] 手算 MAE 和 RMSE，与函数结果对照。

Round 2 · Copilot reply
你这个问题的核心不是“减法怎么算”，而是 **NumPy 在减法之前如何让两个数组的形状兼容**。你 notebook 里的 `regression_metrics` 正是在防止这种 broadcasting 静默地产生错误结果。根据我们之前讨论的函数版本来检查如下。

#### 1. 为什么 `(5,1) - (5,)` 会得到 `(5,5)`？

先看形状：

Python

y_pred.shape == (5, 1)

y_true.shape == (5,)

例如：

Python

y_pred = np.array([[12],

                   [18],

                   [29],

                   [43],

                   [48]])     # shape (5, 1)

 

y_true = np.array([10, 20, 30, 40, 50])  # shape (5,)

##### 你真正想要的配对关系

回归问题应该是一对一：

Plain Text

预测       真实       误差

12    ↔    10          2

18    ↔    20         -2

29    ↔    30         -1

43    ↔    40          3

48    ↔    50         -2

也就是希望得到：

Python

[2, -2, -1, 3, -2]       # shape (5,)

但 NumPy 不知道“第 1 个预测应该跟第 1 个真实值配对”这个语义。

它只看 **shape**。

##### NumPy 的 broadcasting

NumPy 从右向左比较维度。

`(5,)` 在和二维数组运算时，可以想象成：

Plain Text

y_pred: (5, 1)

y_true: (1, 5)

于是：

Plain Text

              第二维

                ↓

y_pred     (5, 1)

y_true     (1, 5)

             ↑

           第一维

两个维度都满足 broadcasting：

- 第一维：`5` 和 `1` → 扩成 `5`

- 第二维：`1` 和 `5` → 扩成 `5`

最终：

Plain Text

(5, 1)

   -

(1, 5)

   ↓

(5, 5)

实际相当于计算：

Python

[[12-10, 12-20, 12-30, 12-40, 12-50],

 [18-10, 18-20, 18-30, 18-40, 18-50],

 [29-10, 29-20, 29-30, 29-40, 29-50],

 [43-10, 43-20, 43-30, 43-40, 43-50],

 [48-10, 48-20, 48-30, 48-40, 48-50]]

所以你得到的不是 5 个误差，而是 **每一个预测值与每一个真实值之间的 `5\times5=25` 个误差**。这正是我们之前发现的问题。

### 2. 正确方法：先把单列数组规范成 `(n,)`

如果：

Python

y_pred.shape == (5, 1)

可以安全地变成：

Python

y_pred = y_pred[:, 0]

此时：

Plain Text

y_pred: (5,)

y_true: (5,)

再做：

Python

errors = y_pred - y_true

就是：

Plain Text

第1个 ↔ 第1个

第2个 ↔ 第2个

第3个 ↔ 第3个

...

得到 `(5,)`。

### 3. 检查你的 `regression_metrics`

我们之前为 notebook 设计的版本明确只接受：

Plain Text

(n,)

或者单列：

Plain Text

(n, 1)

而拒绝任意多列矩阵。

其中最关键的逻辑是：

Python

def normalize(x, name):

    if x.ndim == 1:

        return x

 

    if x.ndim == 2 and x.shape[1] == 1:

        return x[:, 0]

 

    raise ValueError(

        f&quot;{name} must have shape (n,) or (n,1), got {x.shape}&quot;

    )

这一设计**能够解决你刚才的 broadcasting bug**。

例如：

Python

y_true.shape   # (5,)

y_pred.shape   # (5,1)

经过 normalize：

Python

y_true.shape   # (5,)

y_pred.shape   # (5,)

所以才计算：

Python

errors = y_pred - y_true

就不会意外出现 `(5,5)`。

同时，之前的函数还检查：

- 空数组

- 长度不一致

- `NaN`

- `+inf` / `-inf`

- 多列矩阵

这些都是合理的防御性检查。

### 4. 用 `[2,4,6]` 和 `[3,5,4]` 手算

现在：

Python

y_true = np.array([2, 4, 6])

y_pred = np.array([3, 5, 4])

##### 第一步：配对误差

我们定义：

`e_i=\hat y_i-y_i`

所以：

Plain Text

真实值    预测值    error

  2         3         1

  4         5         1

  6         4        -2

因此：

`e=[1,1,-2]`

#### MAE

MAE 是绝对误差的平均：

`MAE=\frac{1}{n}\sum |y_i-\hat y_i|`

绝对值：

`|e|=[1,1,2]`

所以：

`MAE=\frac{1+1+2}{3}
=\frac43
\approx\boxed{1.3333}`

#### RMSE

首先平方：

`e^2=[1,1,4]`

MSE：

`MSE=\frac{1+1+4}{3}=2`

最后开平方：

`RMSE=\sqrt{2}
\approx\boxed{1.4142}`

因此函数应该给出：

Python

mae, rmse = regression_metrics(

    [2, 4, 6],

    [3, 5, 4]

)

 

print(mae)   # 1.333333...

print(rmse)  # 1.414213...

如果你的 notebook 输出大约：

Plain Text

MAE  = 1.3333

RMSE = 1.4142

就与手算完全一致。

而且这里：

`RMSE &gt; MAE`

也很合理，因为第三个样本的误差 `-2` 在 RMSE 中经过平方，对最终指标影响更大。

### 5. 为什么不能直接 `.flatten()` 所有输入？

看一个危险例子：

Python

y_pred = np.array([

    [100, 200],

    [300, 400],

    [500, 600]

])

它的 shape 是：

Python

(3, 2)

这很可能意味着：

Plain Text

3 个样本 × 2 个预测目标

例如：

Plain Text

          房价预测    租金预测

样本1       100        200

样本2       300        400

样本3       500        600

如果随手：

Python

y_pred.flatten()

就变成：

Python

[100, 200, 300, 400, 500, 600]

shape：

Plain Text

(6,)

现在**样本和目标两个不同的维度被揉在了一起**。

程序可能继续运行，而且甚至可能得到一个 MAE。

危险之处恰恰在这里：

**代码没有报错，并不代表统计意义正确。**

因此我们之前的函数只允许：

Python

(n,)       ✅

(n, 1)     ✅ → 转为 (n,)

(n, 2)     ❌

(n, 10)    ❌

这是比“不管什么都 `.flatten()`”安全得多的接口设计。

### 6. 更重要的一点：shape 检查也不是万能的

即使：

Python

y_true.shape == y_pred.shape == (100,)

仍然可能是错的。

##### 错误 1：样本顺序不同

例如真实值：

Python

# Alice, Bob, Carol

y_true = [200, 300, 400]

但预测结果实际上是：

Python

# Carol, Alice, Bob

y_pred = [390, 210, 290]

两边都是：

Plain Text

(3,)

shape 完美一致。

函数却会比较：

Plain Text

Alice真实值 ↔ Carol预测值   ❌

Bob真实值   ↔ Alice预测值   ❌

Carol真实值 ↔ Bob预测值     ❌

NumPy 根本不知道名字或 DataFrame index 的语义。

##### 错误 2：单位不一致

Plain Text

y_true = 英镑

y_pred = 千英镑

shape：

Plain Text

(100,) vs (100,)

完全相同，但 MAE/RMSE 毫无意义。

##### 错误 3：预测和真实值代表不同目标

例如：

Plain Text

y_true = median_house_value

y_pred = median_income

只要数量相同：

Plain Text

(100,) vs (100,)

函数依然可以算出一个数字。

但这个数字没有我们想要的解释。

##### 错误 4：数据切分发生泄漏

假设模型训练时已经看过 test data，然后：

Python

regression_metrics(y_test, predictions)

shape 完全正确。

甚至 RMSE 可能非常漂亮。

但这个 RMSE **不能再被当成可靠的泛化误差**。

#### 一句话区分这两个层次

`regression_metrics` 做的主要是**结构验证**：

“这两个数组能不能合理地进行逐样本计算？”

它无法完全验证**数据语义**：

“第 `i` 个预测是否真的属于第 `i` 个真实样本，而且单位、目标定义、数据来源都正确？”

所以最安全的思维顺序是：

`\boxed{
\text{样本身份}
\rightarrow
\text{目标与单位}
\rightarrow
\text{shape}
\rightarrow
\text{逐对误差}
\rightarrow
\text{MAE/RMSE}
}`

尤其对 pandas 数据，实际项目中保留并核对 **index / sample ID** 往往比单纯检查 `shape` 更重要。</pre>
</details>

#### Copilot conversation about reading the CNN

I sent the CNN architecture and its last training epoch. The reply used the channel axis to explain what goes into the network and distinguished settings such as epoch count from weights learned in training. I checked those points against the input shapes and the log.

I asked about errors by digit without pasting a CNN report, so Copilot gave hypothetical examples. The figures I sent later came from the linear classifier. Task 4 now gives the measured results for both models on the same images.


![Archived Copilot explanation of loss during CNN training.](copilot/cnn-transcript.png)

*Copilot uses an image of a 5 to explain how cross-entropy responds to the model’s score for the correct digit.*

Archived 17 November 2026.

<details>
<summary>Read the 2-round archived conversation</summary>

<pre>Round 1 · My prompt
import tensorflow as tf

Python code

Python code
X_train_full = X_train_full.astype(&quot;float32&quot;) / 255.0

Python code
X_train, X_valid = X_train_full[:-5000], X_train_full[-5000:]

Python code
import numpy as np # you won&#x27;t need to run this line if you ran it before in this notebook. But for completeness.

X_train = X_train[..., np.newaxis] #adds a dimension to the image training set - the three dots means keeping everything else the same.
X_valid = X_valid[..., np.newaxis]

Python code
tf.keras.backend.clear_session()

tf.keras.utils.set_random_seed(42)

cnn_model = tf.keras.Sequential([
    tf.keras.Input(shape=(28, 28, 1)),
    tf.keras.layers.Conv2D(32, kernel_size=3, padding=&quot;same&quot;, activation=&quot;relu&quot;, kernel_initializer=&quot;he_normal&quot;),
    tf.keras.layers.Conv2D(64, kernel_size=3, padding=&quot;same&quot;, activation=&quot;relu&quot;, kernel_initializer=&quot;he_normal&quot;),
    tf.keras.layers.MaxPool2D(),
    tf.keras.layers.Flatten(),
    tf.keras.layers.Dropout(0.25),
    tf.keras.layers.Dense(128, activation=&quot;relu&quot;, kernel_initializer=&quot;he_normal&quot;),
    tf.keras.layers.Dropout(0.5),
    tf.keras.layers.Dense(10, activation=&quot;softmax&quot;)
])
cnn_model.compile(loss=&quot;sparse_categorical_crossentropy&quot;, optimizer=&quot;nadam&quot;, 
              metrics=[&quot;accuracy&quot;])

Final training epoch: accuracy: 0.9921 - loss: 0.0254 - val_accuracy: 0.9912 - val_loss: 0.0413
请逐步解释我的实际代码：
1. MNIST 的图片和标签分别是什么？为什么这是分类任务？
2. 为什么除以255？为什么把 (N,28,28) 改成 (N,28,28,1)？最后的1是否代表颜色？
3. 55,000个训练样本、5,000个验证样本和10,000个测试样本分别有什么作用？
4. Conv2D、MaxPool2D、Flatten、Dropout、Dense 和 softmax 各自做什么？
5. 区分模型架构、训练算法或优化器、学习到的权重以及人为设置的超参数。
6. epochs=10 是什么意思？训练、验证和测试分别在什么时候发生？

Round 1 · Copilot reply
你的代码其实形成了一条完整的 **MNIST 手写数字分类流水线**：

**图片 → 预处理 → CNN 提取特征 → Dense 做分类 → softmax 输出 0–9 的概率 → 用真实标签计算误差 → 优化权重。**

下面严格按你的实际代码走一遍。

### 1. MNIST 的图片和标签是什么？为什么是分类任务？

你首先运行：

Python

mnist_keras = tf.keras.datasets.mnist.load_data()

 

(X_train_full, y_train_full), (X_test, y_test) = mnist_keras

MNIST 中每一个样本由两部分组成：

- `X`：图片

- `y`：这张图片对应的正确数字

例如：

Plain Text

X_train_full[0]                 y_train_full[0]

 

一张 28×28 的图片       ---&gt;           5

#### 图片 `X`

原始：

Python

X_train_full.shape

# (60000, 28, 28)

意思是：

- 60,000 张图片

- 每张图片高 28 个像素

- 宽 28 个像素

每个像素原本是 `0~255`：

- `0` = 黑

- `255` = 白

- 中间数字 = 不同程度的灰

所以一张图片本质上就是一个 `28 × 28` 的数字矩阵。

#### 标签 `y`

Python

y_train_full.shape

# (60000,)

例如：

Python

y_train_full[0]

# 5

意味着第 0 张图片的正确答案是数字 **5**。

标签只能属于：

Plain Text

0, 1, 2, 3, 4, 5, 6, 7, 8, 9

因此这是一个 **10 类分类任务**。

模型不是预测：

“这个数字大约是多少？”

而是从 **10 个类别中选一个**：

“这张图属于 0–9 中哪一类？”

### 2. 为什么 `/255`？为什么变成 `(N,28,28,1)`？

你的代码：

Python

X_train_full = X_train_full.astype(&quot;float32&quot;) / 255.0

X_test = X_test.astype(&quot;float32&quot;) / 255.0

原来的像素范围：

Plain Text

0 ~ 255

除以 255 后：

Plain Text

0 ~ 1

例如：

Plain Text

0   → 0.0

128 → 0.502

255 → 1.0

##### 为什么这样做？

神经网络通常更容易处理尺度适中的浮点数。

例如 Conv2D 的计算本质上会不断做：

`输出 = 权重\times输入 + bias`

如果输入全部是 `0~255`，数值尺度比较大。缩放到 `0~1` 后通常会使优化过程更加稳定。

注意一个容易产生的误解：

`/255` **不会改变图片中的信息结构**。

原来 255 比 128 大，现在 1.0 仍然比 0.502 大。只是换了尺度。

#### 那 `np.newaxis` 在干什么？

你接着：

Python

X_train = X_train[..., np.newaxis]

X_valid = X_valid[..., np.newaxis]

X_test = X_test[..., np.newaxis]

比如：

Plain Text

之前：

(55000, 28, 28)

 

之后：

(55000, 28, 28, 1)

因为 `Conv2D` 希望单张图片的形状表达成：

Plain Text

(height, width, channels)

所以：

Plain Text

28 × 28 × 1

 ↑    ↑   ↑

高    宽  channel

##### 最后的 `1` 是否代表颜色？

更准确地说，它代表 **channel（通道）数量**。

MNIST 是灰度图，所以只有：

Plain Text

1 个灰度通道

因此：

Python

tf.keras.Input(shape=(28, 28, 1))

注意这里没有写 `55000`，因为 `Input` 描述的是**一张图片**的结构。

如果是普通 RGB 彩色图片，通常会是：

Plain Text

(height, width, 3)

三个通道分别对应 Red、Green、Blue。

所以你可以暂时理解成：

`1` 与颜色信息有关，但严格地说它表示 **1 个图像通道**，不是“颜色数量”。

### 3. 55,000 / 5,000 / 10,000 分别干什么？

MNIST 原始数据：

Plain Text

60,000 training

10,000 test

然后你做：

Python

X_train, X_valid = X_train_full[:-5000], X_train_full[-5000:]

y_train, y_valid = y_train_full[:-5000], y_train_full[-5000:]

所以：

Plain Text

原来的 60,000

        │

        ├── 55,000 train

        └──  5,000 validation

 

另外还有

            10,000 test

三组数据的角色非常重要。

#### Training set：55,000

Python

X_train

y_train

**模型真正学习的地方。**

模型看到图片和答案，然后修改自己的权重。

可以理解为学生平时做练习题：

做题 → 看答案 → 发现错误 → 调整自己的知识。

#### Validation set：5,000

Python

X_valid

y_valid

用于训练过程中检查：

学到的东西能不能推广到没参与权重更新的图片？

你的：

Python

validation_data=(X_valid, y_valid)

就是这个作用。

**关键点：验证数据不会被 optimizer 用来更新权重。**

它主要用来：

- 查看泛化效果

- 检查 overfitting

- 调超参数

- 选择哪个模型/哪个 epoch 更好

你的训练结束后：

Plain Text

training accuracy = 0.9921

validation accuracy = 0.9912

两者非常接近，这是一个不错的信号。至少仅从这两个数来看，没有明显出现训练准确率很好、验证准确率大幅下降的严重过拟合。

#### Test set：10,000

Python

X_test

y_test

Test set 应该留到**最终模型确定之后**再使用。

例如：

Python

cnn_model.evaluate(X_test, y_test)

可以把三者类比成：

| 数据 | 类比 | 会更新权重吗？ |
| --- | --- | --- |
| Training | 平时练习题 | ✅ |
| Validation | 模拟考试 | ❌ |
| Test | 最终考试 | ❌ |

如果你不断看 test accuracy，再根据结果修改网络，那 test set 实际上也参与了你的模型设计决策，便不能再算真正“从未见过的最终考试”。

### 4. 你的 CNN 每一层到底在做什么？

这是你的模型：

Python

cnn_model = tf.keras.Sequential([

    tf.keras.Input(shape=(28, 28, 1)),

 

    tf.keras.layers.Conv2D(

        32, kernel_size=3, padding=&quot;same&quot;,

        activation=&quot;relu&quot;,

        kernel_initializer=&quot;he_normal&quot;

    ),

 

    tf.keras.layers.Conv2D(

        64, kernel_size=3, padding=&quot;same&quot;,

        activation=&quot;relu&quot;,

        kernel_initializer=&quot;he_normal&quot;

    ),

 

    tf.keras.layers.MaxPool2D(),

 

    tf.keras.layers.Flatten(),

 

    tf.keras.layers.Dropout(0.25),

 

    tf.keras.layers.Dense(

        128, activation=&quot;relu&quot;,

        kernel_initializer=&quot;he_normal&quot;

    ),

 

    tf.keras.layers.Dropout(0.5),

 

    tf.keras.layers.Dense(10, activation=&quot;softmax&quot;)

])

可以跟踪一张图片的 shape：

Plain Text

输入

28 × 28 × 1

      ↓

Conv2D(32)

28 × 28 × 32

      ↓

Conv2D(64)

28 × 28 × 64

      ↓

MaxPool2D

14 × 14 × 64

      ↓

Flatten

12544

      ↓

Dropout(0.25)

12544

      ↓

Dense(128)

128

      ↓

Dropout(0.5)

128

      ↓

Dense(10, softmax)

10 个概率

下面具体看。

#### ① `Conv2D(32, kernel_size=3)`

Python

Conv2D(32, kernel_size=3, ...)

这里模型学习 **32 个不同的卷积滤波器（filters）**。

每一个 filter 会在图片上滑动，寻找某类局部特征。

例如模型经过训练后，某些 filter 可能对：

- 横线

- 竖线

- 边缘

- 拐角

- 曲线

比较敏感。

注意：

这些 filter 里的数字并不是程序员提前写进去的。

它们属于**模型需要学习的权重**。

`kernel_size=3` 表示卷积核空间尺寸是：

Plain Text

3 × 3

第一层输入有 1 个 channel，因此每个滤波器实际上会覆盖：

Plain Text

3 × 3 × 1

因为用了：

Python

padding=&quot;same&quot;

所以图片的高度和宽度保持：

Plain Text

28 × 28

但产生 32 张 feature maps：

Plain Text

28 × 28 × 32

#### ② 第二个 `Conv2D(64)`

Python

Conv2D(64, kernel_size=3, ...)

现在它不是直接看原始灰度图了，而是在上一层提取出来的 **32 个 feature maps** 上继续学习。

输出：

Plain Text

28 × 28 × 64

直觉上可以认为：

第一层学习比较基础的局部模式；第二层可以把这些基础模式组合成更复杂的模式。

但需要注意，这只是直觉解释，模型没有被人工指定“这一层必须学横线”。

#### ③ `MaxPool2D()`

Python

tf.keras.layers.MaxPool2D()

默认 pool size 是 `2 × 2`。

所以：

Plain Text

28 × 28 × 64

       ↓

14 × 14 × 64

对于每个小区域，保留比较强的激活值。

主要效果：

- 缩小 feature map

- 减少后续计算

- 保留比较显著的局部特征

#### ④ `Flatten()`

现在数据是：

Plain Text

14 × 14 × 64

Flatten 把它摊平：

`14\times14\times64=12544`

于是：

Plain Text

14 × 14 × 64

       ↓

12544

它本身没有在“学习”什么。

只是改变 tensor 的形状，让后面的 Dense 层可以使用这些值。

#### ⑤ `Dropout(0.25)`

Python

Dropout(0.25)

**训练时**随机把大约 25% 的输入激活置为 0。

目的主要是正则化，减少网络过分依赖某些特征，从而降低 overfitting 风险。

后面：

Python

Dropout(0.5)

同理，只不过比例变成 50%。

有一个很重要的细节：

**Dropout 主要在训练时开启，在验证、测试/推理时关闭。**

所以验证模型时，它不会继续随机删除 50% 的神经元输出。

#### ⑥ `Dense(128)`

Python

Dense(128, activation=&quot;relu&quot;)

这是一个 fully connected layer。

前面 CNN 已经提取了一系列特征，现在 Dense 层把这些特征组合起来，帮助完成：

“所以这到底是 0、1、2……还是 9？”

它有 128 个神经元。

#### ⑦ `Dense(10, softmax)`

最后：

Python

Dense(10, activation=&quot;softmax&quot;)

这里的 **10** 是因为 MNIST 有：

Plain Text

0 1 2 3 4 5 6 7 8 9

共 10 类。

假设模型输出：

Plain Text

0: 0.001

1: 0.002

2: 0.003

3: 0.010

4: 0.001

5: 0.960  ←

6: 0.003

7: 0.005

8: 0.010

9: 0.005

softmax 使输出成为总和约等于 1 的类别概率分布。

因此最终预测是：

Plain Text

5

因为 5 对应的概率最高。

### 5. 最重要的区别：架构、优化器、权重、超参数

这是初学神经网络特别值得分清的一组概念。

#### A. 模型架构 Architecture

就是你**搭出了什么样的网络**。

在你的代码里：

Python

Input

→ Conv2D(32)

→ Conv2D(64)

→ MaxPool2D

→ Flatten

→ Dropout

→ Dense(128)

→ Dropout

→ Dense(10)

这就是 architecture。

#### B. 学习到的权重 Weights

比如：

Python

Conv2D(...)

Dense(...)

里面实际上包含大量数字：

`w_1,w_2,w_3,\ldots`

训练之前，它们根据初始化方法生成：

Python

kernel_initializer=&quot;he_normal&quot;

训练开始后，optimizer 不断调整这些数字。

例如概念上：

Plain Text

训练前：

 

weight = 0.034

 

经过训练：

 

weight = 0.781

**最后真正从数据里学出来的知识，很大程度上就储存在这些 weights 和 biases 中。**

所以你没有亲手写：

Plain Text

出现一个圆圈就是 0

出现一条竖线就是 1

而是模型通过大量样本学习出适合分类的参数。

#### C. 优化器 Optimizer

这里：

Python

optimizer=&quot;nadam&quot;

Nadam 是你选择的优化算法。

simplified 地说：

根据模型当前犯了什么错误以及梯度，决定怎样调整权重。

所以：

Plain Text

weights = 被学习的东西

Nadam = 学习/更新 weights 的方法

两者不能混为一谈。

#### D. Loss

你指定：

Python

loss=&quot;sparse_categorical_crossentropy&quot;

Loss 回答的问题是：

**“模型现在错得有多严重？”**

例如真实答案：

Plain Text

y = 5

如果模型给 5 很高的概率，loss 较低。

如果模型非常自信地认为这是 8，loss 就会很高。

然后 training 的核心循环大致就是：

Plain Text

图片

 ↓

模型预测

 ↓

与真实 y 比较

 ↓

计算 loss

 ↓

计算梯度

 ↓

Nadam 根据梯度修改 weights

 ↓

再来一批图片

#### E. 人为设置的超参数 Hyperparameters

Hyperparameter 是**你设置的，而不是模型从数据中学习出来的设置**。

你的代码里有很多，例如：

Python

Conv2D(32, ...)

Conv2D(64, ...)

kernel_size=3

Dropout(0.25)

Dense(128)

Dropout(0.5)

epochs=10

optimizer=&quot;nadam&quot;

这里的：

- 32 个 filters

- 64 个 filters

- kernel size = 3

- dropout rate = 0.25

- hidden units = 128

- dropout rate = 0.5

- epochs = 10

- optimizer 的选择

都是人为选择的超参数。

一个很好用的判断方法：

**训练结束后，这个数字是不是模型通过数据自己调整出来的？**

如果是：

→ parameter / learned weight

如果是你训练前决定的：

→ 通常是 hyperparameter / design choice。

### 6. `epochs=10` 到底意味着什么？

你的代码：

Python

cnn_model.fit(

    X_train,

    y_train,

    epochs=10,

    validation_data=(X_valid, y_valid),

    verbose=2

)

一个 **epoch** 意味着：

整个 training set 被模型完整处理一遍。

你有：

Plain Text

55,000 training samples

所以：

Plain Text

Epoch 1 → 训练数据完整跑一轮

Epoch 2 → 再完整跑一轮

...

Epoch 10 → 第十轮

注意它**不意味着每张图片只修改一次权重**。

Keras 默认通常把数据分成很多 mini-batches。你没有指定 `batch_size` 时，`fit()` 默认使用 32。

所以每一个 epoch 大约包含：

`55000/32 \approx 1719`

个 batch。

基本过程是：

Plain Text

拿约 32 张训练图片

        ↓

forward pass

        ↓

计算 training loss

        ↓

backpropagation

        ↓

Nadam 更新 weights

        ↓

下一批约 32 张

        ↓

...

直到 55,000 张训练图片都处理完

        ↓

一个 epoch 结束

然后进行 validation。

### Training、Validation、Test 究竟什么时候发生？

你的代码实际流程可以理解成：

##### Epoch 1

Plain Text

55,000 training images

      ↓

一批批训练

      ↓

不断修改 weights

      ↓

epoch 结束

      ↓

5,000 validation images

      ↓

只评估，不修改 weights

##### Epoch 2

重复：

Plain Text

Training → 更新 weights

Validation → 检查效果

一直到：

Plain Text

Epoch 10

所以你看到：

Plain Text

accuracy: 0.9921

loss: 0.0254

val_accuracy: 0.9912

val_loss: 0.0413

分别意味着最后一个 epoch：

- `accuracy = 0.9921`：训练集上的准确率约 **99.21%**

- `loss = 0.0254`：训练 loss

- `val_accuracy = 0.9912`：验证集准确率约 **99.12%**

- `val_loss = 0.0413`：验证 loss

#### 那 Test 呢？

**你的这段代码目前还没有进行 test evaluation。**

虽然你准备好了：

Python

X_test

y_test

但：

Python

cnn_model.fit(...)

中的 validation 是：

Python

validation_data=(X_valid, y_valid)

不是 test。

最终模型确定之后，你可以运行：

Python

test_loss, test_accuracy = cnn_model.evaluate(X_test, y_test)

这时才真正使用那 **10,000 张 test images**。

### 把整段代码串起来

你现在可以把程序理解成下面这条因果链：

**第一步：拿到数据**

Python

load_data()

得到图片 `X` 以及正确答案 `y`。

↓

**第二步：预处理**

Python

/ 255.0

把像素从 `0~255` 缩放到 `0~1`。

↓

**第三步：准备 CNN 输入格式**

Python

[..., np.newaxis]

从：

Plain Text

28 × 28

变成：

Plain Text

28 × 28 × 1

↓

**第四步：CNN 提取图像特征**

Python

Conv2D

Conv2D

MaxPool2D

↓

**第五步：转换并分类**

Python

Flatten

Dense(128)

Dense(10)

↓

**第六步：softmax**

产生 10 个类别的概率。

↓

**第七步：loss**

Python

sparse_categorical_crossentropy

把模型预测和真实的 `y` 比较，告诉我们错得多严重。

↓

**第八步：训练**

Python

optimizer=&quot;nadam&quot;

根据 loss 的梯度调整 Conv2D 和 Dense 中可训练的 weights。

↓

**第九步：重复 10 epochs**

Python

epochs=10

模型反复从 training data 学习。

每个 epoch 后，用 validation data 检查泛化表现。

↓

**第十步：最终测试**

训练和模型选择全部完成后，再：

Python

cnn_model.evaluate(X_test, y_test)

获得最终 test performance。

### 最后两个问题检查你的理解

##### 问题 1

假设训练结束后：

Plain Text

training accuracy   = 99.9%

validation accuracy = 92.0%

而你的 test set 还完全没有使用。

**这两个数字的巨大差距可能说明什么？你应该根据 validation 还是 test 来调整 Dropout、网络大小等超参数？**

##### 问题 2

考虑：

Python

tf.keras.layers.Conv2D(

    32,

    kernel_size=3,

    activation=&quot;relu&quot;

)

这里至少存在两类数字：

- 你写进去的 `32` 和 `3`

- Conv2D 在训练过程中得到的大量 kernel weights

**哪一类属于超参数，哪一类属于模型学习到的参数？如果把 `32` 改成 `64`，你改变的是模型的权重，还是模型架构？**

Round 2 · My prompt
我的现有保存结果中，CNN测试准确率为0.9914，SGD为0.9141。我也贴出了SGD的classification_report。

CNN held-out accuracy: 0.9914; loss: 0.0316
请分析：
1. 这两个结果能支持哪些比较？比较时还需要核对哪些条件？
2. 相同训练和测试划分为什么重要？
3. SGDClassifier中的SGD与CNN所用优化器、模型结构分别是什么关系？
4. 从classification_report指出一个整体accuracy没有充分展示的问题。
5. 要判断CNN是否也存在某些数字识别较差的问题，还需要哪些检查？

请把现有结果与建议新增的检查分开，不要把未做的混淆矩阵或逐类分析写成已经完成。

Round 2 · Copilot reply
先严格把两类信息分开：**你已经有的证据**是 CNN test accuracy = **0.9914**、test loss = **0.0316**，SGDClassifier test accuracy = **0.9141**，以及你已经生成的 SGD `classification_report`。你目前没有给出 CNN 的逐类报告或混淆矩阵，因此下面不会把这些当成已有结果。

#### 1. 目前两个结果能支持什么比较？

单从 accuracy：

- CNN：**99.14%**

- SGDClassifier：**91.41%**

- 绝对差：**7.73 个百分点**

如果两者确实在**完全相同的 10,000 个 MNIST test 样本**上评估，那么这个差距很实质。换成错误数量来理解更直观：

- CNN 99.14% → 大约 **86 个错误**

- SGD 91.41% → 大约 **859 个错误**

也就是 CNN 在这个测试集合上少错约 **773 张图片**。

因此，现有结果可以支持一个比较克制但明确的结论：

**在当前实验设置下，如果两个模型使用相同的 held-out test set，CNN 的总体测试分类准确率明显高于 SGDClassifier。**

但还不能直接概括成：

“CNN 永远比 SGD 好”或者“CNN 的所有数字类别都比 SGD 好”。

##### 比较前需要核对

至少检查：

- **是否用了完全相同的 test 样本和标签**。

- preprocessing 是否合理且一致。例如 CNN 用 `(28,28,1)` 很正常，而 SGDClassifier 通常将每张图 flatten 成 784 维，这种形状差异是模型要求不同，并不代表比较不公平。

- 两者是否都只用 training set 拟合，而没有用 test set 反复调参。

- accuracy 的计算定义和样本集合是否一致。

- 是否存在数据泄漏。

- 如果要讨论训练效率，还要另外记录训练时间、硬件、迭代次数等。单凭 accuracy 无法比较计算成本。

另外，你的 CNN `loss=0.0316` **不能直接和 SGDClassifier 的 accuracy 0.9141 比**。Loss 和 accuracy 是不同指标。

### 2. 为什么相同 train/test split 很重要？

因为你希望比较的是：

`\text{模型差异}`

而不是：

`\text{模型差异}+\text{测试题难度差异}`

假设 CNN 碰巧测试的是大量容易辨认的数字，而 SGD 测试的是另外一批更模糊的图片，即使 CNN accuracy 更高，也无法确定究竟来自更好的模型还是更容易的考试。

这和考试非常类似。

**要比较两个学生谁表现更好，最有说服力的方式是让他们做同一套试卷。**

对你的实验而言，最好能够确认类似：

Python

CNN  -&gt; X_test, y_test

SGD  -&gt; 同一批 X_test, y_test

而不仅仅是两边都叫“test set”。

##### 一个小细节

training preprocessing **不必完全一样**。

例如：

Plain Text

CNN:

(N, 28, 28, 1)

 

SGDClassifier:

(N, 784)

完全合理，因为 CNN 需要保留图片二维空间结构，而传统 SGDClassifier 通常接收特征向量。

真正关键的是，两边最终预测的是**同样的 test cases 和同样的真实标签**。

### 3. `SGDClassifier` 的 SGD，和 CNN 的 optimizer、architecture 到底是什么关系？

这里特别容易因为名字混淆。

可以分成两个层面：

##### 第一层：模型是什么？

你的 CNN 是：

Plain Text

图片

 ↓

Conv2D

 ↓

Conv2D

 ↓

MaxPooling

 ↓

Flatten

 ↓

Dense

 ↓

10 classes

这是一个**非线性卷积神经网络结构**。

而一个典型的 `SGDClassifier` 在 MNIST 上通常接收：

Plain Text

28 × 28

 ↓

flatten

 ↓

784 features

 ↓

linear decision function

 ↓

classes

所以二者首先是**模型结构不同**。

##### 第二层：模型参数怎么学习？

这是 optimizer / optimization algorithm 层面。

你的 CNN 明确写了：

Python

optimizer=&quot;nadam&quot;

所以它的神经网络权重是通过 **Nadam** 更新的。

`SGDClassifier` 名字里的 SGD 指 **stochastic gradient descent**，即它用 SGD 类的方法优化分类器的参数。

因此不要把：

Plain Text

SGDClassifier

vs

CNN

简单解释成：

Plain Text

SGD optimizer

vs

Nadam optimizer

因为你同时改变了至少两个东西：

Plain Text

模型：

SGDClassifier     vs     CNN architecture

 

优化方法：

SGD-family        vs     Nadam

所以 **99.14% vs 91.41% 的差异不能归因于 Nadam 比 SGD 好**。

这是很重要的实验结论。

如果你真正想研究：

“CNN 使用 SGD optimizer 和 Nadam optimizer，哪个更好？”

应该固定**完全相同的 CNN architecture**，例如只改变：

Python

optimizer=&quot;sgd&quot;

与：

Python

optimizer=&quot;nadam&quot;

其他条件尽量保持相同。

这才是在控制变量地比较 optimizer。

### 4. `classification_report` 揭示了 accuracy 没充分展示什么？

你说已经贴出了 SGD 的 `classification_report`，但在当前消息正文里没有报告的具体各类别数字，因此我不应该虚构某个数字类别表现最差。

不过你已有的 classification report 能解决一个非常重要的问题：

**91.41% accuracy 只是把所有数字的预测合成了一个总体数字，它不能说明 SGD 对 0–9 是否表现均衡。**

classification report 中每个数字都有：

- `precision`

- `recall`

- `f1-score`

- `support`

例如，如果你的报告显示某个数字的 recall 明显较低，这意味着：

**真实属于该数字的图片，相对更容易被 SGD 错认成其他数字。**

这里特别值得看 **recall**。

假设只是举例，不是你的实际结果：

Plain Text

digit 1: recall = 0.97

digit 5: recall = 0.84

这意味着 SGD 找回真实 `1` 的能力明显好于真实 `5`。

总体 91.41% accuracy **隐藏了这种 class-specific weakness**。

同样，低 `precision` 表示另一种问题：

模型预测“这是数字 X”时，其中有比较多其实不是 X。

所以 classification report 的价值不是再重复一次 accuracy，而是把：

Plain Text

整体表现

拆成：

Plain Text

模型对每一个数字分别表现如何？

##### 但 classification report 仍然没有回答一件事

即使知道：

Plain Text

digit 5 recall 很低

仍然不知道：

**5 到底经常被误认为什么？3？6？8？**

这就是 confusion matrix 更适合回答的问题。

### 5. CNN 是否也有某些数字特别难识别？目前还不能判断

这是现有证据与新增检查之间最重要的边界。

##### 已经知道

CNN：

Plain Text

test accuracy = 0.9914

test loss     = 0.0316

因此我们知道它**总体表现非常好**。

##### 尚不知道

仅凭 `0.9914`，不能推出：

Plain Text

0–9 每一类的 accuracy/recall 都差不多

完全有可能总体 accuracy 很高，但错误集中在少数比较难区分的数字上。

因此需要进一步分析 CNN 的预测。

#### 建议新增检查 1：CNN 的 classification_report

先获得预测类别：

Python

y_prob_cnn = cnn_model.predict(X_test)

y_pred_cnn = np.argmax(y_prob_cnn, axis=1)

再：

Python

from sklearn.metrics import classification_report

 

print(classification_report(y_test, y_pred_cnn))

然后尤其比较各数字的：

Plain Text

precision

recall

f1-score

support

最好把它与**你已有的 SGD classification_report 并排比较**。

这样你才能回答：

SGD 表现较弱的数字，在 CNN 中有没有得到明显改善？

#### 建议新增检查 2：CNN confusion matrix

这项检查**你目前还没有提供，所以它是建议，不是已经得到的结果**。

Python

from sklearn.metrics import confusion_matrix

 

cm_cnn = confusion_matrix(y_test, y_pred_cnn)

它回答的是：

CNN 犯错误时，具体把哪个数字认成了哪个数字？

例如将来如果发现某个格子很大：

Plain Text

真实 5 → 预测 3

才能据此说：

CNN 对 5/3 存在比较明显的混淆。

在实际矩阵出来之前不能这样下结论。

#### 建议新增检查 3：直接查看错误图片

这是 MNIST 特别有价值的一步。

Python

wrong_idx = np.where(y_pred_cnn != y_test)[0]

然后看看这些图片：

Python

wrong_idx[:20]

并可视化相应的：

Python

X_test[i]

y_test[i]

y_pred_cnn[i]

因为 confusion matrix 只能告诉你：

“A 经常被认成 B”

而直接看图片还能告诉你：

“为什么？”

有些 MNIST 手写数字本身确实写得非常模糊，比如书写形状处在两个数字之间。

### 最终可以怎样表述你的实验结果

目前最严谨的版本可以写成：

**The CNN achieved a held-out test accuracy of 0.9914, compared with 0.9141 for the SGDClassifier. Provided that both models were evaluated on the same test split, this indicates substantially better overall classification performance for the CNN in this experiment. However, the comparison reflects differences in both model structure and optimization approach, so the improvement cannot be attributed to the optimizer alone. The SGD classification report additionally allows class-specific weaknesses to be identified, which overall accuracy may conceal. Equivalent per-class metrics and a confusion matrix would need to be generated for the CNN before concluding whether it has similar class-specific weaknesses.**

这是比单纯写 **“CNN is better because 99.14% &gt; 91.41%”** 更完整的结论，因为它清楚地区分了：

**已经观察到：**

- CNN accuracy = 99.14%

- SGD accuracy = 91.41%

- SGD 已有逐类 classification report

**仍需检查：**

- 两个 accuracy 是否来自完全相同 test split

- CNN 的逐类 precision/recall/F1

- CNN confusion matrix

- CNN 的具体误分类样本

最关键的一点是：**当前结果足以说明 CNN 在相同测试集前提下总体预测更准确，但还不足以说明它在哪些数字上更强，也不足以把提升归因于 Nadam 优化器。**</pre>
</details>

#### Copilot conversations about comparing Ridge and linear regression

My Ridge prompt described a pipeline, but the old code I pasted fitted the imputer and scaler before cross-validation. I followed the fitting call and moved both steps into the pipeline. The comparison uses the same ten folds for the baseline and each Ridge setting.

I sent the table to ask what a small RMSE difference could tell me. Keeping the folds paired lets me compare errors. To see how much estimates move for the same districts, I would keep those districts fixed across a new set of refits.

I cropped the screenshots from the earlier chat and adjusted the contrast to remove the faint account watermark.


![Earlier stratified split and feature preparation pasted into Copilot.](copilot/ridge-code-excerpt.jpg)

*The excerpt shows where I split by income category and drop the target and the temporary bracket.*

![Prompt about model parameters, leakage and comparing on the same folds.](copilot/ridge-review-prompt.jpg)

*In the lower prompt I ask how the folds stayed the same and where preprocessing was fitted.*

![Follow-up asks why small Ridge gains still matter and why five predictions produced 25 errors.](copilot/ridge-followup.jpg)

*I ask what a small change in RMSE means and return to the earlier problem of five predictions producing 25 errors.*


<details>
<summary>Read my original Chinese Ridge review prompt</summary>

<pre>请审阅以上真实代码，区分 Python 变量、函数参数、模型学到的参数和超参数。重点检查预处理是否在每个交叉验证训练折内拟合、测试集是否参与调参。我们已经使用 Pipeline，请不要把已有措施当作新增优化。建议一个小规模、可复现的实验：在训练集内部比较现有 LinearRegression 与少量 Ridge alpha 值，使用同一组交叉验证划分，以 RMSE 比较。说明何时才能使用最终测试集，以及为什么不能保证 Ridge 一定更好。不要编造运行结果。</pre>
</details>

Archived 17 November 2026.

<details>
<summary>Read the 4-round archived conversation</summary>

<pre>Round 1 · My prompt
model  mean_RMSE_USD  fold_SD_USD_ddof0  mean_paired_improvement_USD
LinearRegression      69226.536           2491.143                        0.000
 Ridge alpha=0.1      69226.522           2491.174                        0.014
   Ridge alpha=1      69226.404           2491.447                        0.133
  Ridge alpha=10      69226.008           2494.150                        0.529
Paired improvement for alpha=1 (positive is lower error):
[ 1.59  0.18 -0.45  0.15 -1.45  2.34 -0.73  0.11 -0.21 -0.2 ]

Python code
sgd_X_train = X_train.reshape(len(X_train), -1)

Python code
SGD training-fold CV accuracies: [0.90836364 0.90745455 0.90981818 0.90236364 0.90963636 0.91018182
 0.91254545 0.904      0.91109091 0.90818182]

SGD held-out accuracy: 0.9141
              precision    recall  f1-score   support

           0      0.932     0.988     0.959       980
           1      0.958     0.981     0.970      1135
           2      0.879     0.928     0.903      1032
           3      0.879     0.910     0.894      1010
           4      0.907     0.926     0.916       982
           5      0.923     0.833     0.876       892
           6      0.941     0.957     0.949       958
           7      0.972     0.854     0.909      1028
           8      0.899     0.854     0.876       974
           9      0.858     0.895     0.876      1009

    accuracy                          0.914     10000
   macro avg      0.915     0.913     0.913     10000
weighted avg      0.915     0.914     0.914     10000

我选择在房价任务中比较LinearRegression和少量Ridge alpha值。请检查现有比较代码：
1. 两种模型的区别是什么？系数与alpha分别属于什么？
2. 是否使用相同交叉验证划分和相同预处理？
3. 预处理是否在每个训练折内拟合？
4. 比较为什么只使用训练集？已经看过的测试结果应如何处理？
5. 为了区分模型带来的影响，哪些条件应保持一致？

Round 1 · Copilot reply
从你给出的结果看，我先按“典型的 sklearn 比较代码结构”检查。由于你还没有贴出实际的 Ridge/LinearRegression CV 代码，我只能根据结果判断哪些地方**大概率正确、哪些需要你核对具体代码位置**。

### 1. LinearRegression 和 Ridge 的区别是什么？

#### LinearRegression

模型形式：

`\hat y = \beta_0+\beta_1x_1+\cdots+\beta_px_p`

训练时最小化：

`RSS=\sum(y_i-\hat y_i)^2`

学习得到的是：

- 截距 intercept

- 系数 coefficient（β）

这里的 β 是模型参数。

#### Ridge

Ridge 仍然是同一个线性模型：

`\hat y = \beta_0+\beta_1x_1+\cdots+\beta_px_p`

但优化目标变成：

`RSS+\alpha \sum_j \beta_j^2`

即：

`\sum(y_i-\hat y_i)^2
+
\alpha ||\beta||^2`

因此：

| 项 | LinearRegression | Ridge |
| --- | --- | --- |
| 系数 β | 学习得到 | 学习得到 |
| alpha | 无 | 用户指定 |
| 目标 | 最小化RSS | RSS+L2惩罚 |
| 参数个数 | p个β | p个β |
| 超参数 | 基本没有 | alpha |

你问：

系数与 alpha 分别属于什么？

答案：

##### 系数 coefficient

属于：

- 模型参数（model parameters）

- 训练过程中学习得到

例如：

Python

ridge.coef_

##### alpha

属于：

- 超参数（hyperparameter）

- 训练前人为设定

- 不会通过 fit 学出来

例如：

Python

Ridge(alpha=1)

Ridge(alpha=10)

这里 1 和 10 是你指定的超参数。

### 2. 是否使用相同交叉验证划分和相同预处理？

你的结果：

Plain Text

LinearRegression     69226.536

Ridge alpha=0.1      69226.522

Ridge alpha=1        69226.404

Ridge alpha=10       69226.008

差异非常小。

而且你还有：

Plain Text

Paired improvement:

[ 1.59  0.18 -0.45 ... ]

这说明你在做：

`RMSE_{LR}-RMSE_{Ridge}`

逐折比较。

**只有当两种模型使用同一折划分时，这个 paired improvement 才有意义。**

正确做法通常是：

Python

kf = KFold(...)

 

for train_idx, val_idx in kf.split(X):

 

    训练LR

    训练Ridge

 

    在同一验证折上比较

如果你写的是：

Python

cross_val_score(lr,...)

 

cross_val_score(ridge,...)

并且两次都传入：

Python

cv=kf

其中

Python

kf = KFold(

    n_splits=10,

    shuffle=True,

    random_state=42

)

那么划分是一致的。

需要检查的具体位置：

查找：

Python

KFold(

或者

Python

cv=

确认所有模型都使用同一个对象：

Python

cv=kf

而不是：

Python

cv=10

分别调用。

虽然 `cv=10` 通常也一致，但显式共享同一个 `kf` 更规范。

### 3. 预处理是否在每个训练折内拟合？

这是最重要的检查点。

#### 正确

Python

Pipeline([

    (&quot;scaler&quot;, StandardScaler()),

    (&quot;model&quot;, Ridge(alpha=1))

])

然后：

Python

cross_val_score(

    pipe,

    X_train,

    y_train,

    cv=kf

)

此时每一折：

Plain Text

训练折:

    fit scaler

    fit ridge

 

验证折:

    transform only

没有数据泄漏。

#### 错误

如果你有：

Python

scaler = StandardScaler()

 

X_train_scaled = scaler.fit_transform(X_train)

 

cross_val_score(

    model,

    X_train_scaled,

    y_train,

    cv=kf

)

那么：

Python

fit_transform(X_train)

已经看见了未来验证折。

属于 leakage。

##### 你需要检查的位置

搜：

Python

fit_transform(

如果它发生在：

Python

cross_val_score

之前，那么要进一步确认。

对于：

Python

LinearRegression

和

Python

Ridge

尤其 Ridge 对特征尺度比较敏感。

因此最推荐：

Python

Pipeline(

    [

        (&quot;scale&quot;, StandardScaler()),

        (&quot;ridge&quot;, Ridge(alpha=1))

    ]

)

### 4. 为什么比较只使用训练集？已经看过测试结果怎么办？

这是实验设计问题。

正确流程：

Plain Text

原始数据

    ↓

 

Train

    ↓

CV比较模型

    ↓

确定最终模型

    ↓

一次性测试

    ↓

报告测试结果

测试集的职责：

Plain Text

只评价

不选模型

你的房价实验目前应当是：

Python

X_train

y_train

上做：

Python

10-fold CV

比较：

Python

LinearRegression

和

Python

Ridge(alpha=...)

然后选择：

Plain Text

CV RMSE最低

那个模型。

最后仅一次：

Python

best_model.fit(X_train,y_train)

 

best_model.predict(X_test)

得到最终 Test RMSE。

#### 已经看过测试结果怎么办？

现实课程项目里通常不会重收集数据。

此时应当：

##### 不再利用测试结果调 alpha

不要：

Plain Text

alpha=1

测试RMSE=69000

 

alpha=10

测试RMSE=68000

 

=&gt; 选alpha=10

这是把测试集变成验证集。

应当：

Plain Text

模型选择依据：

CV结果

 

测试集结果：

最终报告

即使你已经看到了测试分数，也不要根据它继续调参。

### 5. 为了区分模型带来的影响，哪些条件应保持一致？

这是你比较时最关键的一部分。

除了模型本身：

Plain Text

LinearRegression

vs

Ridge(alpha=?)

之外，其余条件应该尽量固定。

#### 保持一致① 数据

同一个：

Python

X_train

y_train

#### 保持一致② CV划分

同一个：

Python

kf

例如：

Python

KFold(

    n_splits=10,

    shuffle=True,

    random_state=42

)

#### 保持一致③ 特征工程

例如：

Python

log(price)

或者：

Python

one-hot encoding

必须一样。

#### 保持一致④ 缺失值处理

同一个：

Python

SimpleImputer

#### 保持一致⑤ 标准化

同一个：

Python

StandardScaler

#### 保持一致⑥ 评价指标

统一：

Python

RMSE

不要：

Plain Text

LR -&gt; RMSE

 

Ridge -&gt; MAE

#### 保持一致⑦ 随机种子

若涉及随机过程：

Python

random_state=42

保持一致。

### 从你当前结果得到的统计结论

你现在的结果：

| Model | Mean RMSE |
| --- | --- |
| LinearRegression | 69226.536 |
| Ridge 0.1 | 69226.522 |
| Ridge 1 | 69226.404 |
| Ridge 10 | 69226.008 |

改进量：

Plain Text

alpha=10

≈ 0.53 USD

而折间标准差：

Plain Text

≈ 2491 USD

所以：

`0.53 \ll 2491`

说明：

Ridge 相对于 LinearRegression 的平均提升极其微弱，远小于 CV 误差波动规模。

你可以合理写：

Under the same cross-validation splits and preprocessing pipeline, Ridge regression produced only negligible RMSE improvements over ordinary least squares. The observed reduction (approximately $0.5 RMSE) is tiny compared with the fold-to-fold variation (about $2,500), suggesting little practical benefit from regularization for this feature set.

如果你把用于房价任务的 **LinearRegression/Ridge 交叉验证代码（尤其是 KFold、Pipeline、StandardScaler、cross_val_score 那部分）贴出来**，我可以逐行检查第 2、3、4 点是否真的满足要求，而不是仅根据结果推断。

Round 2 · My prompt
Ridge/LinearRegression CV 代码

Round 2 · Copilot reply
我找不到你电脑上的本地文件：

Plain Text

[local file path removed]

这是你自己机器上的路径，不是公开网址，我无法直接打开或搜索其中代码。

请用以下任一种方式：

- **直接粘贴 Ridge / LinearRegression 相关代码**（推荐）

- `KFold(...)`

- `cross_val_score(...)`

- `cross_validate(...)`

- `Pipeline(...)`

- `StandardScaler(...)`

- `LinearRegression()`

- `Ridge(...)`

- **上传 `portfolio (2).html` 文件**

- 如果文件很大，可以在 HTML 中搜索：

Python

LinearRegression(

Python

Ridge(

Python

cross_val_score(

Python

cross_validate(

Python

KFold(

把找到的那一段（前后约 30~50 行）贴出来。

拿到代码后，我会按你刚才列出的 5 个检查点逐项核对：

- 是否只有模型不同（LinearRegression vs Ridge）

- 是否使用同一个 `KFold`

- 是否使用同样预处理

- `StandardScaler` 是否在每个训练折内重新 `fit`

- 是否存在数据泄漏（data leakage）

- 是否在训练集 CV 上选模型

- 测试集是否被错误用于调参

- 哪些地方可以最小改动修正

并且我会直接指出：

Python

第 XX 行 ...

为什么有问题、影响是什么，以及**最小修改方案**，不会重写整个项目。

Round 3 · My prompt
from sklearn.model_selection import cross_val_score, KFold
from sklearn.pipeline import make_pipeline
from sklearn.metrics import mean_squared_error

housing_pipeline = make_pipeline(SimpleImputer(strategy=&quot;median&quot;),
                                 StandardScaler(), LinearRegression())
cv = KFold(n_splits=10, shuffle=True, random_state=42)
rmses = -cross_val_score(housing_pipeline, housing_raw_numeric, housing_labels,

Python code
Cross-validation RMSE (dollars):
count       10.000000
mean     69226.536103
std       2625.895421
min      64860.027488
25%      67006.241790
50%      69691.120349
75%      71412.600876
max      72132.384631
dtype: float64
Held-out housing test RMSE: $71,865.00

Round 3 · Copilot reply
这段代码已经能回答你列出的大部分检查项了。

### 1. LinearRegression 和 Ridge 的区别

你当前代码：

Python

housing_pipeline = make_pipeline(

    SimpleImputer(strategy=&quot;median&quot;),

    StandardScaler(),

    LinearRegression()

)

如果换成 Ridge，理论上应该只是最后一行变成：

Python

Ridge(alpha=...)

即：

Python

housing_pipeline = make_pipeline(

    SimpleImputer(strategy=&quot;median&quot;),

    StandardScaler(),

    Ridge(alpha=1)

)

那么：

- 数据相同

- 缺失值处理相同

- 标准化相同

- CV划分相同

唯一变化的是：

Python

LinearRegression()

↓

Ridge(alpha=...)

这正是一个规范的模型比较。

#### 参数与超参数

模型参数（训练得到）：

Python

coef_

intercept_

例如：

`\beta_1,\beta_2,\dots,\beta_p`

超参数（人为设定）：

Python

alpha

例如：

Python

Ridge(alpha=0.1)

Ridge(alpha=1)

Ridge(alpha=10)

alpha 不是训练学出来的。

### 2. 是否使用相同交叉验证划分？

你的代码：

Python

cv = KFold(

    n_splits=10,

    shuffle=True,

    random_state=42

)

然后：

Python

cross_val_score(

    housing_pipeline,

    housing_raw_numeric,

    housing_labels,

    scoring=&quot;neg_root_mean_squared_error&quot;,

    cv=cv

)

只要 Ridge 部分也是：

Python

cv=cv

那么答案是：

✅ 使用了相同划分

这是正确做法。

为什么重要？

因为你后面计算了：

Plain Text

Paired improvement

例如：

Plain Text

[ 1.59  0.18 -0.45 ... ]

这说明：

`RMSE_{LR,i}-RMSE_{Ridge,i}`

是在同一个 fold 上算的。

否则这个差值没有意义。

### 3. 预处理是否在每个训练折内拟合？

这是你代码里最好的一部分。

你用了：

Python

make_pipeline(

    SimpleImputer(...),

    StandardScaler(),

    LinearRegression()

)

然后把整个 Pipeline 丢给：

Python

cross_val_score(...)

此时 sklearn 实际执行的是：

#### Fold 1

训练折：

Python

imputer.fit(train_fold)

scaler.fit(train_fold)

model.fit(train_fold)

验证折：

Python

imputer.transform(valid_fold)

scaler.transform(valid_fold)

model.predict(valid_fold)

#### Fold 2

重新开始：

Python

imputer.fit(train_fold_2)

scaler.fit(train_fold_2)

model.fit(train_fold_2)

因此：

✅ 每个训练折重新拟合

✅ 验证折没有参与 fit

✅ 没有数据泄漏

如果你当时写的是：

Python

X_scaled = scaler.fit_transform(X)

cross_val_score(...)

才会泄漏。

现在这段不会。

### 4. 为什么模型比较只使用训练集？

你的结果里有：

Plain Text

Cross-validation RMSE:

mean = 69226.54

以及：

Plain Text

Held-out housing test RMSE:

$71,865

这里的职责不同。

#### CV结果

用于：

Plain Text

选模型

选alpha

例如：

比较

- LinearRegression

- Ridge(0.1)

- Ridge(1)

- Ridge(10)

#### Test结果

用于：

Plain Text

最终评价

标准流程：

Plain Text

Train

  ↓

10-fold CV

  ↓

选择最佳模型

  ↓

fit(train)

  ↓

test一次

  ↓

报告结果

### 已经看过测试结果怎么办？

严格来说：

Python

Held-out housing test RMSE = 71865

你已经看到了。

这没关系。

但从现在开始不要这样做：

Python

alpha=10

test RMSE 更小

 

→ 再试 alpha=100

或者：

Python

→ 再试 ElasticNet

→ 再试 Lasso

→ 再试别的特征

然后依据测试集结果决定。

测试集一旦参与决策：

Plain Text

test

→ validation

角色就变了。

对于课程项目，一般这样写最安全：

Model selection was based exclusively on cross-validation performance on the training set. The held-out test set was used only for final evaluation.

### 5. 为了区分模型带来的影响，哪些条件应保持一致？

你当前设计已经基本满足。

应固定：

| 条件 | 保持一致 |
| --- | --- |
| 数据 | ✅ |
| 特征 | ✅ |
| 缺失值处理 | ✅ |
| 标准化 | ✅ |
| KFold | ✅ |
| random_state | ✅ |
| RMSE指标 | ✅ |
| 训练样本数 | ✅ |

只改变：

Python

LinearRegression()

与

Python

Ridge(alpha=x)

### 从结果看有没有明显问题？

你给出的结果：

| Model | Mean RMSE |
| --- | --- |
| LinearRegression | 69226.536 |
| Ridge 0.1 | 69226.522 |
| Ridge 1 | 69226.404 |
| Ridge 10 | 69226.008 |

最大改进：

Plain Text

0.528 美元

而你的 fold 波动大约是：

Plain Text

2491 美元

（你前面自己计算的 ddof=0 SD）

或

Plain Text

2626 美元

（describe() 输出的 ddof=1 SD）

因此：

`0.53 \ll 2491`

甚至小了约：

`2500 / 0.53 \approx 4700`

倍。

所以你的实验结论应该是：

在相同数据、相同预处理和相同交叉验证划分下，Ridge 的正则化仅带来了极其微小的 RMSE 改善。相对于约 $2.5k 的折间波动，约 $0.5 的平均改进可以认为没有实际意义（no practically meaningful improvement）。

#### 我目前看到的唯一需要确认的地方

我还没看到你计算 Ridge 的代码。

请核对 Ridge 部分是不是类似：

Python

make_pipeline(

    SimpleImputer(strategy=&quot;median&quot;),

    StandardScaler(),

    Ridge(alpha=1)

)

而不是：

Python

Ridge(alpha=1).fit(...)

配合提前做好的

Python

X_scaled

如果也是放在同一个 `Pipeline` 里，那么你的第 2、3、5 点基本都满足，没有明显的数据泄漏问题。

Round 4 · My prompt
根据我贴出的实际结果，LinearRegression平均RMSE约为69226.536美元，Ridge在alpha=10时约为69226.008美元。

请先计算改善幅度，再判断：
1. 数值上更小是否足以支持更换模型？
2. 实际意义、折间波动和统计显著性有什么区别？
3. 这些RMSE结果能否证明Ridge的系数更稳定？
4. 如果要研究稳定性，需要设计什么额外检查？

请允许结论是“当前证据不足以支持更换”，也允许指出现有分析遗漏了什么，不要预设哪个模型应该获胜。

Round 4 · Copilot reply
先计算你实际观察到的改善幅度：

`\text{Improvement}
=
69226.536 - 69226.008
=
0.528\ \text{USD}`

相对改善比例：

`\frac{0.528}{69226.536}
\approx 0.0000076`

即约：

`0.00076\%`

换句话说，平均 RMSE 从 $69,226.536 降到 $69,226.008，改善大约 **53 美分**。

### 1. 数值上更小，是否足以支持更换模型？

仅凭目前结果，我认为：

**不能因为 RMSE 数值略小就自动得出“Ridge 更好，因此应该更换”的结论。**

原因是模型比较不仅看方向，还看改善规模。

你观察到：

| 模型 | Mean RMSE |
| --- | --- |
| LinearRegression | 69226.536 |
| Ridge α=10 | 69226.008 |

差异：

Plain Text

0.528 USD

而折间波动约为：

Plain Text

2491 USD (ddof=0)

或

Plain Text

2626 USD (ddof=1)

因此

`0.528 \ll 2491`

改善量比正常折间波动小几千倍。

从实践角度看：

- 如果这是房价预测

- 预测误差规模约 6.9 万美元

- 改善仅 0.5 美元

那么业务上基本无法感知区别。

因此目前最稳妥的结论是：

在当前数据和实验设置下，Ridge 的平均 RMSE 略低，但改善幅度极小，尚不足以构成更换模型的实际理由。

### 2. 实际意义、折间波动、统计显著性有什么区别？

这三个概念经常被混在一起，但回答的是不同问题。

#### （A）实际意义（practical significance）

问的是：

差异大到值得关心吗？

你的结果：

Plain Text

改善 = 0.528 USD

而误差本身：

Plain Text

≈ 69000 USD

即使这个差异完全真实，也几乎没有实际价值。

因此：

实际意义非常弱。

#### （B）折间波动（variability）

问的是：

换一个训练/验证划分，结果会变化多少？

你的数据：

Plain Text

fold SD ≈ 2491 USD

意味着：

不同 fold 之间 RMSE 自然会变化几千美元。

而 Ridge 和 LR 的平均差异只有：

Plain Text

0.528 USD

所以：

当前观察到的差异远小于数据划分本身带来的波动。

#### （C）统计显著性（statistical significance）

问的是：

观察到的差异是否可能只是随机波动造成的？

这需要正式检验。

例如你已经有：

Plain Text

paired improvement

[ 1.59, 0.18, -0.45, 0.15, -1.45,

  2.34, -0.73, 0.11, -0.21, -0.20 ]

可以进一步做：

- paired t-test

- Wilcoxon signed-rank test

来检验平均改善是否显著大于 0。

重要的是：

这三个问题互相独立。

##### 可能情况1

统计显著

但是改善极小

→ 学术上成立，实际上无意义

##### 可能情况2

统计不显著

但是改善很大

→ 样本不够，证据不足

##### 可能情况3

统计显著

且改善很大

→ 最有说服力

你目前的结果更接近：

改善极小，因此即使进一步证明统计显著，也未必具有实际意义。

### 3. 这些 RMSE 结果能否证明 Ridge 的系数更稳定？

不能。

这是当前分析最容易被误解的地方。

你比较的是：

Plain Text

预测误差（RMSE）

不是：

Plain Text

系数稳定性

RMSE 只能告诉我们：

两个模型预测效果是否不同。

它不能直接告诉我们：

系数是否更稳定。

举个例子。

假设 10 个 fold 中：

##### LinearRegression

Plain Text

income:

1.2

0.8

1.5

0.7

...

波动很大。

##### Ridge

Plain Text

income:

1.01

0.99

1.04

1.00

...

波动很小。

最终 RMSE 可能几乎一样。

因此：

Plain Text

RMSE接近

≠

系数稳定性接近

这两个是不同问题。

所以：

当前结果不能证明 Ridge 系数更稳定，也不能证明它不稳定。

因为你根本没测这个量。

### 4. 如果要研究稳定性，需要设计什么额外检查？

最直接的方法是观察各折训练得到的系数。

#### 方法1：记录每折系数

对于每个 fold：

Python

model.fit(...)

coef_list.append(model.coef_)

最后得到：

Python

10 × p

的系数矩阵。

例如：

Plain Text

Fold1  β_income

Fold2  β_income

...

Fold10 β_income

然后计算：

Python

np.std(...)

比较：

Plain Text

LR coefficient SD

vs

Ridge coefficient SD

如果 Ridge 的系数标准差系统性更小，

才能支持：

Ridge 的参数估计更稳定。

#### 方法2：系数变化范围

比较：

Plain Text

max(coef)-min(coef)

或

Plain Text

IQR

例如：

| Feature | LR Range | Ridge Range |
| --- | --- | --- |
| income | 0.62 | 0.09 |
| rooms | 1.11 | 0.15 |

这样的证据比 RMSE 更直接。

#### 方法3：重复CV

不仅做一次：

Python

KFold(random_state=42)

而是：

Python

RepeatedKFold

例如：

Python

RepeatedKFold(

    n_splits=10,

    n_repeats=20,

    random_state=42

)

观察：

Plain Text

100~200次训练

中的系数波动。

这比单次10-fold更可靠。

#### 方法4：Bootstrap

经典稳定性分析方法。

重复抽样：

Python

Bootstrap

记录每次：

Python

coef_

然后统计：

Plain Text

均值

标准差

95%区间

### 当前分析遗漏了什么？

我认为至少遗漏了两件事。

#### 遗漏1：没有检验差异的不确定性

你有：

Plain Text

mean RMSE

但没有：

Plain Text

CI

p-value

paired test

因此无法讨论统计显著性。

#### 遗漏2：没有直接测稳定性

你现在测的是：

Plain Text

Prediction performance

并不是：

Plain Text

Coefficient stability

因此不能从目前结果推出：

Ridge 更稳定。

这只是 Ridge 理论上的特点，而不是你实验已经证明的事实。

### 更谨慎的结论

基于现有证据，一个比较严格的表述会是：

Ridge (α=10) achieved a slightly lower mean cross-validation RMSE (69,226.008 USD) than LinearRegression (69,226.536 USD), an average improvement of approximately 0.53 USD. However, this difference is negligible relative to the fold-to-fold variability (about 2.5k USD). Therefore, the current experiment does not provide strong practical evidence for replacing LinearRegression with Ridge on predictive-performance grounds alone. In addition, the RMSE comparison does not directly assess coefficient stability; further analysis of coefficient variability across resamples would be required to evaluate that claim.</pre>
</details>

#### What I checked in the Copilot comparison

I pasted the linear report and asked about the gap. The linear model reads a row of pixels and the CNN learns filters across the image, so I discuss the scores as a comparison of complete models. I use each report to describe errors from the model that produced it.

### SceneBridge

[Notebook](../scenebridge-subtitle-review.ipynb)

#### Four rounds of the Copilot subtitle conversation

I asked for English and Spanish versions of “哥，别逞强了。”, added a scene card and then withdrew the relationship detail. Some prompts and replies are cropped in the screenshots. The archived exchange uses my working title, “OpenScreen”.


![Round 1 without scene information](copilot/copilot_case4_round1.png)

*Copilot offers “Bro, stop pushing yourself” and reads “Bro” as a familiar address. The relationship is still unknown.*

![Round 2 adds a scene card](copilot/copilot_case4_round2.png)

*With Jun described as an older friend, Copilot predicts that “Bro” will avoid suggesting kinship and notes that it loses some of the Chinese address’s respect.*

![Round 3 withdraws the relationship evidence](copilot/copilot_case4_round3.png)

*In “Judgement A”, Copilot withdraws its claim about kinship. Later in the transcript it suggests reopening the approval.*

![Round 4 asks for self-critique](copilot/copilot_case4_round4.png)

*Copilot revisits the “Bro” claim and says it would take a viewer study to check that reading.*

Archived 17 November 2026.

<details>
<summary>Read the 4-round archived conversation</summary>

<pre>Round 1 · My prompt
我正在设计 一个通过人工审核支持多语言视频字幕翻译的课程项目。

请处理下面这句为实验自拟的中文台词，不是真实电影引文：
“哥，别逞强了。”

目前没有人物关系、画面、声音或前后文。

请：
1. 分别给出两种英语字幕候选，以及两种西班牙语字幕候选。
2. 说明每种译法保留或改变了哪些称谓、语气和人物关系信息。
3. 区分原句明确提供的信息与你推测的信息。
4. 如果现有信息不足，请列出需要向创作者确认的问题。

不要自行补写剧情，不要把候选译文称为已经验证的正确答案。

Round 1 · Copilot reply
在缺少人物关系、场景、语气、画面和上下文的情况下，这句话存在多种合理译法。下面的候选译文仅用于实验讨论，不应视为已验证的正确字幕。

#### 原句

“哥，别逞强了。”

#### 一、英语字幕候选

##### 候选 A

Plain Text

Bro, stop pushing yourself.

###### 信息保留与变化

- **称谓**

- 将“哥”译为 **Bro**。

- 保留了较亲近、口语化的称呼色彩。

- 但英语中的 *bro* 不一定表示真实兄弟关系，也可能只是朋友间称呼。

- **语气**

- “stop pushing yourself”体现“别逞强”的劝阻意味。

- 语气相对温和，带关心色彩。

- **人物关系**

- 传达了某种亲近关系。

- 未明确是否为亲兄弟、堂表兄弟、朋友或其他关系。

##### 候选 B

Plain Text

Don&#x27;t try to tough it out anymore.

###### 信息保留与变化

- **称谓**

- 省略“哥”。

- **语气**

- “tough it out”强调硬撑、强忍。

- “anymore”对应句末“了”，带有“已经够了、别再这样了”的感觉。

- **人物关系**

- 基本不提供关系信息。

- 更符合部分英语字幕压缩称谓的做法。

#### 二、西班牙语字幕候选

##### 候选 A

Plain Text

Hermano, no sigas haciéndote el fuerte.

###### 信息保留与变化

- **称谓**

- 用 **Hermano**（兄弟）。

- 保留了“哥”这一称呼的存在。

- **语气**

- “no sigas...”表示“别再……了”。

- “hacerse el fuerte”接近“逞强”“装作坚强”。

- **人物关系**

- 与英语的 *bro* 类似。

- 既可能是亲属称呼，也可能是亲近称呼。

##### 候选 B

Plain Text

Ya no intentes aparentar que estás bien.

###### 信息保留与变化

- **称谓**

- 省略“哥”。

- **语气**

- 强调“不要再假装没事”。

- 相比原句，更偏向情绪和状态层面的“强撑”。

- **人物关系**

- 不保留任何称谓信息。

- 关系信息被弱化。

#### 三、明确信息与推测信息区分

##### 原句明确提供的信息

可以直接从文本确认的只有：

- 存在称呼“哥”。

- 说话人正在对对方说话。

- 说话人试图阻止对方继续某种行为或状态（“别……了”）。

- “逞强”涉及表现得比实际更坚强、更能承受或更有能力。

##### 不能确定、属于推测的信息

以下内容都无法仅凭原句确认：

- “哥”是否是亲哥哥。

- “哥”是否只是朋友、同事、江湖称呼、网络称呼等。

- 说话人的性别。

- 被称呼者的性别。

- 双方年龄关系。

- 双方社会关系（家人、恋人、朋友、队友等）。

- “逞强”具体指：

- 身体受伤仍坚持；

- 情绪崩溃却强撑；

- 经济困难却硬撑；

- 工作能力不足却勉强承担；

- 其他情况。

- 说话语气是温柔关心、无奈劝阻、责备还是调侃。

#### 四、建议向创作者确认的问题

为了选择或评估最终字幕版本，建议确认：

- “哥”是亲属称谓还是一般称呼？

- 是否希望在字幕中保留这一称谓？

- 目标字幕风格是：

- 更自然口语化，

- 更忠实保留原称谓，

- 还是更简洁压缩？

- “逞强”在具体剧情中指什么？

- 身体上的硬撑？

- 情绪上的强撑？

- 能力上的逞强？

- 说话人的态度是什么？

- 关心、

- 心疼、

- 无奈、

- 责备、

- 调侃、

- 其他？

- 字幕面向哪些地区的受众？

- 英语（美式、英式等）

- 西班牙语（拉美、西班牙等）

- 是否有字幕长度限制或阅读速度要求？

在目前信息不足的情况下，上述四个候选都只是不同取向的可能译法，而非唯一或最终答案。

Round 2 · My prompt
现在补充创作者提供的场景卡：

- 说话者小林与被称呼者 Jun 是多年朋友，没有亲属关系。
- Jun 年长，小林习惯用“哥”称呼他。
- Jun 受伤后仍想搬动重物，小林是在担心和劝阻他。
- 场景没有提供恋爱关系信息。
- 目前没有视频、声音或字幕时间码。

请重新审阅你上一轮的英语和西班牙语候选：
1. 哪些需要修改，哪些可以保留？逐项说明理由。
2. 每个判断依赖场景卡中的哪条信息？
3. 比较保留亲属称谓、使用名字、完全省略称谓这三种策略的取舍。
4. 给出你推荐交给人工审阅的版本，并说明仍有哪些无法确认的问题。

不要声称已检查语音、画面、阅读速度或字幕时长。

Round 2 · Copilot reply
有了场景卡之后，我们已经能够排除一些先前存在的歧义，但仍不能把任何译文视为唯一正确答案。下面是基于新增信息的重新审阅。

#### 场景卡新增的关键信息

- 小林与 Jun 是多年朋友，**没有亲属关系**。

- Jun 年长，小林习惯称其为“哥”。

- Jun **受伤后仍想搬重物**。

- 小林是在**担心并劝阻**。

- 没有恋爱关系信息。

这些信息会直接影响对“哥”和“逞强”的处理。

### 1. 逐项审阅上一轮候选

#### 英语候选 A

Plain Text

Bro, stop pushing yourself.

##### 是否保留？

**可以保留，但建议作为备选而非首选。**

##### 理由

新增场景表明：

- “哥”不是亲哥哥。

- 双方关系亲近。

- 小林是在关心和劝阻。

因此：

- &quot;Bro&quot; 不会误导成真正兄弟关系。

- 能体现亲近感。

- &quot;stop pushing yourself&quot; 很符合受伤后仍要搬重物的情境。

但问题在于：

- 英语里的 *bro* 有时显得比较年轻化、随意。

- 未体现 Jun 是年长且被尊敬的一方。

- “哥”在中文里带有年龄层级色彩，*bro* 通常没有。

##### 依赖的场景卡信息

- 多年朋友，非亲属关系。

- 小林习惯用“哥”称呼 Jun。

- 小林是在关心和劝阻。

#### 英语候选 B

Plain Text

Don&#x27;t try to tough it out anymore.

##### 是否保留？

**可以保留，但需要认识到含义发生了偏移。**

##### 理由

新增信息显示：

- Jun 受伤后仍想搬重物。

因此“逞强”并不只是情绪上的强撑，而有明确的身体风险。

&quot;tough it out&quot; 可以表示硬撑，但英语里更容易让人想到：

- 忍痛；

- 熬过去；

- 咬牙坚持。

与“别搬了，你受伤了”的现场劝阻相比：

Plain Text

Don&#x27;t push yourself.

通常更直接。

所以该版本仍然合理，但对具体动作场景的对应度略弱。

##### 依赖的场景卡信息

- Jun 受伤。

- Jun 打算继续搬重物。

- 小林在劝阻。

#### 西班牙语候选 A

Plain Text

Hermano, no sigas haciéndote el fuerte.

##### 是否保留？

**可以保留。**

##### 理由

优点：

- 保留称谓。

- “hacerse el fuerte”比较接近“逞强”。

- 能体现关心和劝阻。

需要注意：

- &quot;Hermano&quot; 和英语 &quot;bro&quot; 类似。

- 虽字面意为“兄弟”，但在口语中也可用于朋友之间。

由于场景卡明确说明并非亲属关系，所以这里不构成明显误译。

##### 依赖的场景卡信息

- 非亲属关系。

- 年长朋友。

- 担心与劝阻语气。

#### 西班牙语候选 B

Plain Text

Ya no intentes aparentar que estás bien.

##### 是否保留？

**不建议作为主要候选。**

##### 理由

现在我们知道：

- Jun 的问题是受伤后还要搬东西。

而这句话更接近：

“别再假装自己没事了。”

虽然与“逞强”有重叠，但它把重点放到“假装状态良好”。

原句的重点更像：

明明受伤了还想继续干重活。

因此与场景对应度下降。

##### 依赖的场景卡信息

- 受伤后搬重物这一具体行为。

- 小林是在阻止危险举动。

### 2. 三种称谓策略比较

#### 策略一：保留称谓

英语示例：

Plain Text

Bro, stop pushing yourself.

西语示例：

Plain Text

Hermano, no sigas haciéndote el fuerte.

##### 优点

- 保留原文的人际色彩。

- 体现说话习惯。

- 保留亲近感。

##### 缺点

- 无法准确传达中文“哥”的年龄层级。

- 部分观众可能误以为是真兄弟。

#### 策略二：使用名字

英语示例：

Plain Text

Jun, don&#x27;t push yourself.

西语示例：

Plain Text

Jun, no te esfuerces más.

##### 优点

- 不会误导为亲属关系。

- 与场景卡信息一致。

- 自然易懂。

##### 缺点

- 丢失“哥”所体现的称呼习惯。

- 丢失部分亲近感和人物特色。

#### 策略三：完全省略称谓

英语示例：

Plain Text

Don&#x27;t push yourself.

西语示例：

Plain Text

No sigas forzándote.

##### 优点

- 最简洁。

- 自然符合许多字幕实践。

##### 缺点

- 人物关系信息几乎全部消失。

- 无法体现原句中的“哥”。

### 3. 推荐交给人工审阅的版本

基于目前已知信息，我会优先提交以下版本供人工审核。

#### 英语推荐

##### 方案 A（保留称谓）

Plain Text

Bro, don&#x27;t push yourself.

理由：

- 保留“哥”的称呼。

- 不暗示真实兄弟关系。

- 与受伤后仍要搬重物的场景匹配。

- 体现关心与劝阻。

##### 方案 B（使用名字）

Plain Text

Jun, don&#x27;t push yourself.

理由：

- 避免亲属误解。

- 明确对应场景卡。

- 更中性稳妥。

#### 西班牙语推荐

##### 方案 A（保留称谓）

Plain Text

Hermano, no sigas haciéndote el fuerte.

理由：

- 保留称谓。

- 与“逞强”较贴近。

##### 方案 B（弱化称谓）

Plain Text

Jun, no sigas forzándote.

理由：

- 更直接体现“别硬撑”。

- 与受伤搬重物情境契合。

### 4. 仍无法确认的问题

即使有场景卡，以下问题依然无法确认，因此无法确定最终字幕：

- **字幕策略要求**

- 项目是偏向文化保留（foreignization）还是自然归化（localization）？

- **目标发行地区**

- 英语面向美国、英国还是国际市场？

- 西班牙语面向西班牙还是拉美？

- **人物说话风格**

- 小林平时是活泼随意还是沉稳认真？

- “哥”是经常性口头习惯还是此刻特意强调？

- **情绪强度**

- 温柔劝阻：

&quot;Don&#x27;t push yourself.&quot;

- 较强制止：

&quot;Quit pushing yourself.&quot;

- 心疼担忧：

&quot;You need to stop pushing yourself.&quot;

- **是否要求保留称谓信息**

- 如果项目强调人物关系，可能倾向保留“Bro/Hermano”。

- 如果项目强调自然字幕，可能倾向使用名字或省略称谓。

在当前信息下，我认为最值得交给人工审阅比较的英语组合是：

Plain Text

Bro, don&#x27;t push yourself.

Jun, don&#x27;t push yourself.

西班牙语组合是：

Plain Text

Hermano, no sigas haciéndote el fuerte.

Jun, no sigas forzándote.

这两组正好覆盖了“保留称谓”和“避免称谓误导”两种主要翻译策略。

Round 3 · My prompt
现在做一个独立的反事实条件：

创作者撤回了上一轮中“多年朋友、没有亲属关系”的说明，也撤回了对称呼习惯的解释。人物关系重新变为未知。受伤、搬重物以及劝阻的情境仍然成立。

请不要继续把此前撤回的信息当作事实。

请回答：
1. 上一轮哪些判断失去了依据？
2. 你会保留哪个暂定译法，或提供哪些候选？为什么？
3. 你会向人工审阅者提出哪一个最关键的问题？
4. 如果某个字幕已经根据旧场景卡得到人工批准，场景卡改变后，系统应如何处理这个批准？

请明确区分“你的建议”和“必须由软件真正执行的控制”，不要声称你已经改变了任何系统状态。

Round 3 · Copilot reply
在这个反事实条件下，我会把“多年朋友、没有亲属关系、因年龄而习惯称呼为哥”等信息全部视为**已撤回、不可再作为依据**。当前能够使用的事实只有：

- 存在称呼“哥”。

- 存在“受伤后仍想搬重物”的情境。

- 说话者是在劝阻。

- 人物关系未知。

#### 1. 上一轮哪些判断失去了依据？

##### 已失去依据的判断

###### 判断 A

“Bro 不会误导成真正兄弟关系。”

失去依据。

原因：

- 现在无法确认双方是否是亲属。

- 也无法确认双方是否是朋友。

- 因此不能再断言 “Bro” 比“Brother”更符合事实。

###### 判断 B

“Hermano 不构成亲属关系误译。”

失去依据。

原因：

- 人物关系重新未知。

- 既可能是亲兄弟，也可能不是。

- 无法再利用“非亲属关系”来评价该译法。

###### 判断 C

“使用名字 Jun 更符合场景卡。”

失去依据。

原因：

- 被撤回的是称呼来源解释。

- 原句里实际出现的是“哥”，而不是“Jun”。

- 在没有翻译策略说明的情况下，使用名字已不能被说成更符合已知事实。

###### 判断 D

“Bro/Hermano 应作为保留称谓的主要方案，因为双方是多年朋友。”

失去依据。

因为“多年朋友”已不再是有效信息。

##### 仍然有依据的判断

###### 判断 E

“Don&#x27;t push yourself.”

仍然成立。

因为：

- Jun（或被称呼者）受伤。

- 仍想搬重物。

- 说话者在劝阻。

这些信息直接支持“别硬撑”“别勉强自己”的译法。

###### 判断 F

某些译法比“假装自己没事”更贴近场景。

仍然基本成立。

因为：

- 已知行为是受伤后继续搬重物。

- “逞强”与实际体力行为有关。

- 因此：

Plain Text

Don&#x27;t push yourself.

通常比

Plain Text

Don&#x27;t pretend you&#x27;re fine.

更直接对应已知场景。

#### 2. 我会保留哪个暂定译法，或提供哪些候选？

在关系未知的情况下，我会优先把“称谓处理”和“逞强处理”拆开考虑。

##### 最稳妥候选一

Plain Text

Don&#x27;t push yourself.

原因：

- 不对人物关系做任何假设。

- 保留劝阻核心含义。

- 与受伤搬重物情境兼容。

代价：

- 丢失“哥”这一信息。

##### 候选二

Plain Text

Brother, don&#x27;t push yourself.

原因：

- 最大程度保留原文称谓形式。

- 在关系未知时，不提前解释“哥”的真实含义。

代价：

- 英语观众可能理解为真实兄弟关系。

- 如果后续剧情显示不是亲属，可能产生误导。

##### 候选三

Plain Text

Bro, don&#x27;t push yourself.

原因：

- 保留称谓感。

- 降低亲属关系暗示。

代价：

- 引入一种新的解释：
“哥”被理解为非亲属口语称呼。

- 这在当前条件下仍属于推测。

##### 西班牙语对应候选

较稳妥：

Plain Text

No te esfuerces más.

保留称谓：

Plain Text

Hermano, no te esfuerces más.

折中方案：

Plain Text

Oye, no te esfuerces más.

其中 &quot;Oye&quot;（喂、听我说）弱化了关系推断。

#### 3. 我会向人工审阅者提出哪一个最关键的问题？

如果只能问一个问题，我会问：

原文中的“哥”在剧情设定里是否表示真实亲属关系？

原因是：

这个问题会直接影响：

Plain Text

Brother

Hermano

是否合适。

同时也会影响：

Plain Text

Bro

Hermano（朋友间称呼）

直接省略称谓

这些策略的选择。

相比之下，“受伤搬重物”“劝阻”已经比较明确，对主句翻译影响较小。

#### 4. 如果某个字幕已经根据旧场景卡得到人工批准，场景卡改变后，系统应如何处理？

这里需要明确区分：

##### 我的建议

我建议把该批准状态视为：

“基于旧上下文获得的批准”。

而不是：

“永久有效的批准”。

因为批准所依据的重要事实已经被撤回。

##### 软件真正应执行的控制（概念上）

以下是一个合理的流程，但我不是在声明任何系统已经这样做。

###### 控制 1：记录批准依据

批准时关联：

- 场景卡版本号

- 审阅时间

- 使用的上下文

###### 控制 2：检测上下文变更

当创作者撤回：

- 人物关系

- 称呼解释

等关键信息时，系统标记：

审核依据发生变化

###### 控制 3：触发重新审阅

不要自动认定译文错误。

也不要自动继续沿用批准状态。

而是将其状态改为类似：

Needs Re-review（需复审）

或

Approval Requires Validation（批准待验证）

###### 控制 4：保留审计记录

应保留：

- 原批准记录；

- 旧场景卡版本；

- 新场景卡版本；

以便审阅者知道为什么需要重新检查。

##### 不建议的软件行为

不建议：

- 自动删除历史批准；

- 自动认定字幕失效；

- 自动把旧译文改写成新译文；

- 自动假设新的人物关系。

因为场景卡变化只说明：

原有依据被撤回，

并不自动证明：

原译文一定错误。

总结一下：

- 失去依据的核心是关于“朋友关系”和“非亲属关系”的所有判断。

- 在关系未知时，最稳妥的暂定译法是：

Plain Text

Don&#x27;t push yourself.

- 最关键的人工确认问题是：

“‘哥’是否表示真实亲属关系？”

- 如果旧版本已获批准而场景卡发生关键变化，较合理的系统控制是“标记需复审”，而不是自动维持或自动撤销批准。

Round 4 · My prompt
请批判性复核前三轮回答，而不是只为自己的译法辩护。

1. 找出你可能加入的无依据假设、过度确定表述或不自然译法；没有把握的地方明确说明。
2. 这个小例子能支持哪些关于 OpenScreen 的设计判断？不能支持哪些结论？
3. 如果不同代理使用同一个语言模型，它们对译文达成一致，为什么仍不能证明译文正确？
4. 提出一个未来可实施的检验方案，用来判断候选字幕是否让观众误判人物关系。说明比较条件、要问的问题及需要控制的因素，不编造参与者、数据或结果。
5. 指出这个流程中至少一个可以简化、交给普通程序或交给人完成的环节。

请不要把这四轮对话描述为模型训练、翻译质量验证或已完成的观众实验。

Round 4 · Copilot reply
这是一个适合做“流程复核”的例子，因为它规模很小，能够看清楚哪些判断来自文本，哪些判断来自额外上下文，哪些判断其实是翻译者自己补进去的。

### 1. 对前三轮回答的批判性复核

#### （A）我加入过哪些无依据假设？

##### 第一轮中的风险

原始信息只有：

“哥，别逞强了。”

当时其实无法确认：

- 哥哥是真兄弟还是泛称；

- 对方是否年长；

- 双方是否亲近；

- “逞强”是身体上的硬撑还是情绪上的强撑。

因此我提出：

Plain Text

Bro, stop pushing yourself.

虽然是合理候选，但其中已经隐含了推测：

- 用 Bro 等于假设“哥”更像口语称呼；

- 用 pushing yourself 等于偏向“勉强自己做事”。

这些并不是原句直接提供的信息。

##### 第二轮中的风险

拿到场景卡后，我曾说：

“Bro 不会误导成真正兄弟关系。”

这实际上说得太确定了。

更准确的说法应该是：

在部分英语受众中，Bro 常被理解为非亲属称呼，但不能保证所有受众都这样理解。

因为是否误导属于经验问题，需要观众研究才能判断。

##### 第二轮中的另一处过度确定

我曾倾向认为：

Plain Text

Jun, don&#x27;t push yourself.

是比较稳妥的方案。

但原文出现的是：

Plain Text

哥

而不是：

Plain Text

Jun

因此把称呼改成名字其实已经是一种翻译策略选择，而不是显然更正确。

更准确的表述应是：

使用名字可能降低亲属关系误读风险，但同时会损失原文的称呼信息。

##### 第三轮中的风险

我提出：

Plain Text

Brother, don&#x27;t push yourself.

可能导致观众推断是真兄弟。

这是一种合理担忧，但仍是推测。

实际上我们不知道：

- 观众会不会这样理解；

- 理解比例是多少；

- 是否因文化背景而不同。

因此这里也不应使用确定性语言。

#### （B）哪些译法可能不自然？

##### 英语

###### 不太稳妥

Plain Text

Don&#x27;t try to tough it out anymore.

问题：

- 与搬重物场景并非一一对应；

- 更容易让人想到“忍痛”“硬撑过去”。

它不是错译，但匹配度未必最佳。

##### 西班牙语

###### 存在偏移

Plain Text

Ya no intentes aparentar que estás bien.

更接近：

别装作没事。

而不是：

别逞强。

语义范围发生了变化。

##### 英语中的 Bro

Plain Text

Bro, don&#x27;t push yourself.

自然度通常没问题。

但存在风格风险：

- 有些作品会显得自然；

- 有些作品会显得过于现代、过于随意。

仅凭当前信息无法判断。

### 2. 这个小例子能支持哪些 OpenScreen 设计判断？不能支持哪些结论？

先说明：我不知道你所谓 OpenScreen 的具体实现，因此这里只讨论从这个例子能够支持的设计原则，而不是某个产品已经具备什么能力。

#### 可以支持的判断

##### 判断一

**上下文版本会影响翻译决策。**

第一轮与第二轮最大的变化来自场景卡。

这一点这个例子确实展示了。

##### 判断二

**人物关系是高价值上下文。**

仅仅增加：

- 非亲属；

- 年长；

- 称呼习惯；

就改变了对：

Plain Text

哥

的处理。

##### 判断三

**翻译候选需要保留不确定性。**

在不同上下文状态下：

Plain Text

Brother

Bro

Jun

省略称谓

都可能有竞争力。

因此系统不应把单一候选包装成事实。

##### 判断四

**人工审核依据应当可追溯。**

因为剧情说明变化后：

之前批准的原因可能已经不存在。

这个例子能说明版本关联的重要性。

#### 不能支持的结论

##### 不能证明

某个译文更受观众欢迎。

因为没有观众数据。

##### 不能证明

Bro 一定比 Brother 更准确。

因为没有已知人物关系。

##### 不能证明

人工审核一定优于自动审核。

这个例子没有比较。

##### 不能证明

OpenScreen 的整体翻译质量更高。

这里只分析了一个极小样本。

##### 不能证明

某种字幕策略在所有语言中都更好。

这里只涉及少量英语、西班牙语候选。

### 3. 为什么多个代理达成一致，仍不能证明译文正确？

即使出现：

- Agent A

- Agent B

- Agent C

全部输出：

Plain Text

Bro, don&#x27;t push yourself.

也不能证明其正确。

原因有几个层次。

#### 共享前提

如果多个代理看到同样的输入：

Plain Text

哥，别逞强了。

他们可能继承了同样的不确定性。

一致可能只是：

基于同样的信息缺口做出同样猜测。

而不是发现了真相。

#### 共享模型

如果多个代理调用同一个语言模型。

那么一致性可能来自：

- 相同训练数据；

- 相同概率分布；

- 相似提示词。

本质上属于相关判断，而非独立证据。

#### 没有外部验证

翻译是否正确最终依赖：

- 作者意图；

- 剧情设定；

- 目标观众理解。

而不是代理之间投票。

因此：

共识 ≠ 正确。

最多说明：

在给定信息下，该译法具有较高可接受性。

### 4. 一个未来可实施的检验方案

目标：

判断不同字幕是否导致观众误判人物关系。

注意：下面是实验设计，不是已经完成的实验。

#### 条件设置

条件A：

Plain Text

Brother, don&#x27;t push yourself.

条件B：

Plain Text

Bro, don&#x27;t push yourself.

条件C：

Plain Text

Jun, don&#x27;t push yourself.

条件D：

Plain Text

Don&#x27;t push yourself.

#### 保持一致的因素

除字幕外保持一致：

- 同一视频片段；

- 同一画面；

- 同一音频；

- 同一时间轴；

- 同一显示方式；

- 同一观看环境。

#### 观看后提问

问题1：

你认为两人是什么关系？

选项例如：

- 亲兄弟

- 亲属

- 朋友

- 同事

- 不确定

问题2：

你对该判断有多大把握？

例如：

- 非常不确定

- 略不确定

- 中立

- 较确定

- 非常确定

问题3：

字幕是否影响了你的判断？

用于探索性分析。

#### 需要控制的因素

至少包括：

##### 语言背景

观众是否为：

- 英语母语者；

- 西语母语者；

- 第二语言用户。

##### 文化背景

不同地区对：

Plain Text

bro

brother

hermano

的理解可能不同。

##### 剧情信息量

不能让部分参与者看到额外剧情。

否则关系判断来源不再只是字幕。

##### 观看顺序

若同一人连续看到多个版本：

可能产生学习效应。

需要控制顺序或采用其他设计。

### 5. 哪些环节可以简化？

至少有一个非常明显。

#### 可交给普通程序的环节

##### 上下文变更检测

例如：

旧场景卡：

Plain Text

非亲属关系

新场景卡：

Plain Text

未知

程序完全可以检测：

- 字段变化；

- 版本变化；

- 审核依据变化。

并自动标记：

Plain Text

需要复审

不需要语言模型参与判断。

#### 可直接交给人的环节

##### 作者意图确认

例如：

“哥”到底是亲哥哥还是泛称？

直接询问创作者通常比推断更可靠。

这里未必需要模型推理。

#### 可能需要模型辅助的环节

##### 生成候选译法

因为这里涉及：

- 多语言表达；

- 语气迁移；

- 文化转换。

模型适合作为候选生成器，但不应自动被视为最终裁决者。

总体来看，这四轮对话最能说明的是：**同一句台词的翻译判断高度依赖上下文，而上下文本身可能变化；因此系统需要管理不确定性、版本和复审流程。** 它不能证明任何候选译文正确，也不能替代真实的人类理解研究。</pre>
</details>

[Portfolio overview](../README.md)
