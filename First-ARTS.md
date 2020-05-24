Welcome to the ARTS wiki!

This is the first ARTS.

# Algorithm: Two Sum  

Given an array of integers, return indices of the two numbers such that they add up to a specific target.

You may assume that each input would have exactly one solution, and you may not use the same element twice.

Example:
```
Given nums = [2, 7, 11, 15], target = 9,

Because nums[0] + nums[1] = 2 + 7 = 9,
return [0, 1].
```

## My solution:

```{.C++ .numberLines startFrom="1"}
class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
        unordered_map<int, int> nums_index;
        for (int i = 0; i < nums.size(); ++i)
            nums_index[nums[i]] = i;
        
        for (int i = 0; i < nums.size(); ++i) {
            int complement = target - nums[i];
            if (nums_index.find(complement) != nums_index.end() && 
                nums_index[complement] != i)
                return vector<int>{i, nums_index[complement]};
        }
        
        throw domain_error("can't find two numberssuch that they add up to the target");
    }
};
```

***

# Review: [Markdown base syntax](https://www.markdownguide.org/basic-syntax/#headings "The Markdown elements outlined in John Gruber's design document.")

这篇文章的内容源自***Jonh Gruber's design document***。[^1]

这篇文章主要介绍了标题、段落、换行、强调（字体加粗、斜体）、引用、简单代码或代码块、链接、图片、特殊字符处理等基础语法。

这些介绍可以对初学者提供帮助，完成黑白文本的基本编辑，但是稍微复杂，如代码高亮、表格、富文本等需求就超出了本文的介绍范畴了。

关于代码的高亮，或不需要通过缩进4个空格或1个Tab来形成代码块的方法，文字里提供了一个站内页面[Extended Syntax](https://www.markdownguide.org/extended-syntax/#fenced-code-blocks "Fenced Code Blocks")进行补充说明。

* 容易混淆的段落与换行（Line Breaks）

    这两者容易混的地方是：段落间的间距比换行的间距大。段落好理解，就是一段话。关于换行我的理解是一段话或一句话没有表达完，但出于屏幕或一行长度的限制，使用换行到下一行继续描述。

    Markdown书写过程中，如果没有使用段落或换行的语法，所有的相邻的正文将会连成一整行。

    段落的语法：两段之间多一个空行；<br>
    换行的语法：一行话末尾添加2个或以上的空格，或者添加一个`<br>`

* 找到一个小工具[Typora](https://typora.io/#windows "window 版本下载")，用于测试、编辑或查看Markdown

    *吐槽*  安装时win10居然提示这个软件的发布者为*unknown*，简直不知道吐槽win10好还是作者好。

    功能还是很不错的，试用了几个网站上介绍的功能，基本都有，不过没试全，我下载这个软件的目的主要用于验证语法是否正确。编辑还是*VIM*比较顺手。

引用**John Gruber**对Markdown的介绍，补充说明什么是Markdown。

> Markdown is a text-to-HTML conversion tool for web writers. Markdown allows you to write using an easy-to-read, easy-to-write plain text format, then convert it to structurally valid XHTML (or HTML).
>
> Thus, “Markdown” is two things: (1) a plain text formatting syntax; and (2) a software tool, written in Perl, that converts the plain text formatting to HTML. 
>
> ***
>
> Markdown是一个文本到HTML的转换工具。写作者可以通过Markdown实现简易文本格式编辑读写，并自动转换成预期的网页排版（HTML）。
>
> 因此，Markdown主要干两件事：（1）提供一个简易文本格式的语法；（2）一个采用Perl编写的软件工具，用于将特定格式的简易文本转换成网页格式。

[^1]: 经查找，源头应该为##John Gruber##的个人网站[Daring Fireball](https://daringfireball.net/)下的[Markdown](https://daringfireball.net/projects/markdown/)页面。

***

# Tip: Fenced code blocks of Markdown

## 代码及代码块的基本用法

* 单行代码：用键盘左上角的2个倒引号（backticks）`` **`** ``号来包含代码，比较容易将这个符号看成单引号'，***这里需要特别注意***。
* 多行代码：在每一行代码开头缩进4个空格，或者缩进1个Tab即可形成代码段。根据测试结果，单行缩进也可以形成代码段，2行代码中间的空行可以不用缩进。

## 代码段的另一种玩法

单独一行3个倒引号`` ``` ``或3个波浪号（tildes）` ~~~ `在代码段前和代码段后即可，代码段可以正常编写。如下

~~~
```
// This is code to say hello
printf("Say hello\n");

// do something

```
~~~

## 代码段语法高亮

在第一行三个`` ``` ``或` ~~~ `末尾紧跟编码语言，如C/C++/Java/Python等，即可形成代码高亮

## 代码行号

与语法高亮类似，不过末尾需要改为`{.C++ .numberLines startFrom="1"}`，这里假定采用C++编码，`startFrom="1"`表示从第一行开始编号，如有需要，可以更改该数字。

还有查到其他用法，这里就不一一列举了，有兴趣的朋友可以自己去查找，这里有个[帖子](https://stackoverflow.com/questions/25133223/jekyll-fenced-code-blocks-with-line-numbers)分享一下。

***

# Share: 关于工具的思考

目前995，学习压力有点大，这里仅分享一些关于工具的思考与大家探讨交流。

这里说的工具主要指的是能帮助我们便捷工作或学习的软件工具，可以是现成的，也可以是自己写的脚本或小应用程序。使用工具的好处是可以提升工作或学习的效率与质量，坏处是得花时间去找到好用的工具或者花时间去写一个可用的工具。相比之下，只要我们的工作带有重复性，那么使用工具的坏处比起好处来说就显得微不足道了。

我把习惯使用工具去提升效率与质量的思维称作工具性思维。从程序员的角度来看，我十分推荐使用工具解决问题，因为很多重复性的工作在开始时是无法预期的。对我来说，思维导图、脚本、git、vim都是不可或缺的，否则工作难度将提升好几倍，效率则降低好几倍。

我总结，通常人们不使用工具的原因有以下几个：

1. 不知道有工具可用；
1. 不知道去哪里找工具用；

    前面两者，可用试试与身边的高手多交流，了解一些工具的名字或查找工具的关键字，以此为突破点扩展自己的视野，慢慢挖掘好用的工具；

1. 不知道自己也可以制造工具，哪怕很简单的工具；
    
    对于程序员来说，写一些脚本或小程序来帮助解决重复劳动，我想是十分划算的，你觉得呢？

1. 现有的工具不太会用，也不愿意去挖掘其功用；
1. 总觉得目前的效率已经很高，不想尝试新工具；
1. 已经很习惯目前的工作方式了，不想跳出舒适区；

    对于难以跳出舒适区的人来说，我们无能为力，最难改变的就是不想改变的人。
    
    不过这里我们可以反思一下，到底是什么原因导致了我们不愿跳出舒适区？那里是真的舒适区吗？如果能体验一下工具的好处，我们是否有动力改变现状？
    
    这里没有答案，如果你愿意思考这些问题，并愿意行动起来，那么恭喜，说明你已经超越大部分人了！

推荐一个大家都能用的上的工具吧

    思维导图：可以帮助你更好整理思维，它的原则是简洁、发散性思维。具体用什么公司的思维导图就不说了，网上很多，有收费的有免费的，自己找更有成就感。

