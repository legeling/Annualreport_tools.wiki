## 引言

此项目笔者主要发过三篇文章，分别对应本项目的三层逻辑，即：

1. **信息获取（包括公司代码，公司简称，年份，年报地址）**

[[巨潮资讯网A股上市公司年报链接爬虫（详细分析过程+成品）](https://zhuanlan.zhihu.com/p/631300189)](https://zhuanlan.zhihu.com/p/631300189)

2. **目标信息下载并转义（下载目标区间的年报并转为txt格式）**

[[【python实战】2.批量从表格提取链接多线程下载并实现pdf转txt（附2010-2021年上市公司TXT版年报）](https://zhuanlan.zhihu.com/p/627337960)](https://zhuanlan.zhihu.com/p/627337960)

3. **目标信息数据分析（对目标区间年报进行文本分析）**

[[【Python爬虫实战】3.A股上市公司年报关键词词频分析](https://zhuanlan.zhihu.com/p/628611213)](https://zhuanlan.zhihu.com/p/628611213)
用简单的流程图表示如下：

![](https://cdn.nlark.com/yuque/0/2023/jpeg/22569186/1685416366851-c4ccbf9a-4a1a-4c0a-b9fd-beffe11d1bab.jpeg)
本文主要是对该项目进行总结，以方便读者更好的理解，并对代码进行了更新，提供了更多参数和接口，方便对代码进行修改实现多样化需求。
**当然！既然已经做了这么多工作，笔者顺便进行流量一些常用的分析，如参考吴非企业数字化转型的数据，不敢私藏，也分享给大家！**
**⭐️项目代码已及时更新至网盘与github，相关资源的具体获取方式请查查看文末~**
[[https://github.com/legeling/Annualreport_tools](https://github.com/legeling/Corporate-annual-report-analysis-and-crawling)](https://github.com/legeling/Corporate-annual-report-analysis-and-crawling)



















## 更新内容

### 2.1获取企业基本数据

**新特性：**

- [x] 更友好的进度显示
- [x] 更多可选参数，支持年份区间下载

**参数部分代码：**

```python
if __name__ == '__main__':
    # 全局变量
    # 排除列表可以加入'更正后','修订版'来规避数据重复或公司发布之前年份的年报修订版等问题，
    exclude_keywords = ['英文', '摘要','已取消','公告']
    global counter
    global sum
    counter = 1  # 计数器
    setYear = 2022 #设置下载年份
    Flag = True #是否开启批量下载模式
    if Flag:
        for setYear in range(2004,2022):
            counter = 1  # 计数器
            main(setYear)
            print(f"----{setYear}年下载完成")
    else:
        main(setYear)
        print(f"----{setYear}年下载完成")
```

如代码中所示，目前提供修改排除变量名，指定年份或者年份区间下载。
以及先进的下载进度显示：`当前年份下载进度 8.33 %`，手动滑稽。

### 2.2年报批量下载并转格式

**新特性：**

- [x] 可选择是否删除年报PDF原文件
- [x] 支持自定义命名结果文件夹
- [x] 提供区间年份的批量处理

**参数代码：**

```python
if __name__ == '__main__':
    # 是否删除pdf文件，True为是，False为否
    flag_pdf = True
    # 是否批量处理多个年份，True为是，False为否
    Flag = False
    if Flag:
        #批量下载并转换年份区间
        for year in range(2004,2022):
            # ===========Excel表格路径，建议使用绝对路径，务必请自行修改！！！！！！！===========
            file_name = f"/Users/文档/MyProgram/PycharmProjects/财报数据/年报/年报链接_{year}【公众号：凌小添】.xlsx"
            # 创建存储文件的文件夹路径，如有需要请修改
            pdf_dir = f'年报文件/{year}/pdf年报'
            txt_dir = f'年报文件/{year}/txt年报'
            main(file_name,pdf_dir,txt_dir,flag_pdf)
            print(f"{year}年年报处理完毕，若报错，请检查后重新运行")
    else:
        #处理单独年份：
        #特定年份的excel表格，请务必修改。
        year = 2022
        file_name = f"/Users/文档/MyProgram/PycharmProjects/财报数据/年报/年报链接_{year}【公众号：凌小添】.xlsx"
        pdf_dir = f'年报文件/{year}/pdf年报'
        txt_dir = f'年报文件/{year}/txt年报'
        main(file_name, pdf_dir, txt_dir, flag_pdf)
        print(f"{year}年年报处理完毕，若报错，请检查后重新运行")
```

其中`file_name`为文章1中得到的excel表格路径，请务必按照自己电脑的路径修改，建议使用绝对路径，并注意文件名格式是否一致。
`flag_pdf`为是否删除pdf文件的开关，打开后会删除下载的pdf文件以节省空间。
`Flag`为是否开启批处理，注意，若开启批处理，请务必注意路径和文件名格式。
**⚠️注意事项：**
程序使用logging模块输出日志，请先安装并配置，如果需要直接输出，请修改代码中的输出部分从`logging.info`或`logging.error`修改为`print`

### 2.3文本分析

**新特性：**

- [x] 支持自选关键词，定制你需要的结果
- [x] 支持指定年份的统计
- [x] 无需再手动移动数据
- [x] 新增统计总字数的功能

**运行结果：**
![image.png](https://cdn.nlark.com/yuque/0/2023/png/22569186/1685427109251-18410ba8-f28f-4038-9e47-a70b1a9be14f.png#averageHue=%23f2f2f2&clientId=ua8608136-cef0-4&from=paste&height=496&id=ub400e798&originHeight=992&originWidth=1766&originalType=binary&ratio=2&rotation=0&showTitle=false&size=300897&status=done&style=none&taskId=ua9644c3a-17e2-441d-8e8f-7be26ca2a16&title=&width=883)
**参数代码：**

```python
if __name__ == '__main__':
    # 设置要提取的关键词列表，此处请自行修改！！！！
    keywords = ['人工智能', '物联网', '财务共享', '利润', '数字化',  '云计算', '大数据', '互联网']
    # 要分析的年报所在的文件夹，尽量使用绝对路径，可以是多级目录
    folder_path = "/Users/文档/MyProgram/PycharmProjects/财报数据/年报文件"
    result_name = "词频分析结果【公众号凌小添】.xlsx"
    # 是否筛选特定年份，为列表模式，设置为 None 则不筛选
    # flag = None
    flag = ['2020','2021','2022']

    # 是否开启统计文本总字数
    enable_word_count = True

    # 处理文件夹中的所有txt文件，并将结果存储到Excel表格中
    try:
        process_files(folder_path, keywords, result_name, flag, enable_word_count)
    except Exception as e:
        print("文件处理失败！！")
        print(str(e))
#！！！注意：如果程序运行无反应，多半是路径和txt文件命名问题！
    # 推荐文件名命名格式：“600519_贵州茅台_2019.txt”
    # 本代码亦支持如下格式：“600519-贵州茅台2019年年度报告.txt”
```

其中，`keywords`为要统计的关键词，`folder_path`为文件夹路径，你可以如下图所示层级放置文件夹，并将`folder_path`设置为`"你的文件路径/年报文件"`即可。
![image.png](https://cdn.nlark.com/yuque/0/2023/png/22569186/1685428631116-96f662e4-169a-4efc-b4bb-3e9668f55959.png#averageHue=%23323437&clientId=ua8608136-cef0-4&from=paste&height=173&id=u48d1ce5e&originHeight=346&originWidth=354&originalType=binary&ratio=2&rotation=0&showTitle=false&size=16378&status=done&style=none&taskId=ud4b88fa7-991d-487d-b76e-854c273b15a&title=&width=177)
`flag`为筛选的年份，如`flag = ['2020', '2021']`这将只处理这些年份的文件。如果你不想筛选年份，可以将` flag `设置为 None。
⚠️**注意事项：**

- 请确保在运行代码之前已安装所需的依赖库，如` jieba、xlwt`
- 文件夹路径 `(folder_path)` 中可以包含多个文件夹，但务必包含要处理的文本文件`txt`。
- 如果程序运行无反应，多半是路径和txt文件命名问题！推荐文件名命名格式：“600519_贵州茅台_2019.txt”。本代码亦支持如下格式：“600519-贵州茅台2019年年度报告.txt”。

## 实际应用

目前很多学者都使用文本挖掘的方式来构建某些特定的变量，例如：

> 从变量设计的技术实现上来看，本文通过Python爬虫功能归集整理了上海交易所、深圳交易所全部A股上市企业的年度报告，并通过Java PDFbox库提取所有文本内容，并以此作为数据池供后续的特征词筛选。在企业数字化转型特征词的确定上，本文基于学术领域和实业领域进行了分项讨论

本文参考吴非的方法，选择`企业数字化转型（DCG）`作为研究目标，并使用如图所示的关键词。

![image.png](https://cdn.nlark.com/yuque/0/2023/png/22569186/1685429118263-2d253fbb-2862-4175-8356-6ed26c0f1194.png#averageHue=%23ebebeb&clientId=ua8608136-cef0-4&from=paste&height=430&id=u6dfbb941&originHeight=860&originWidth=984&originalType=binary&ratio=2&rotation=0&showTitle=false&size=429764&status=done&style=none&taskId=u835558f5-4055-480e-9152-be8b45cd57d&title=&width=492)
**参考如图所示的76个关键词，本文得到了2010-2022年数字化转型词频的Excel文件，不藏私，直接分享给大家！详见文末。**

而关于如何计算`DCG`吴非所著文章如图所示，本文不做探讨。
![image.png](https://cdn.nlark.com/yuque/0/2023/png/22569186/1685429282335-62348737-e498-4819-ae44-063ac6d4da14.png#averageHue=%23ebebeb&clientId=ua8608136-cef0-4&from=paste&height=217&id=u2121cda1&originHeight=434&originWidth=1496&originalType=binary&ratio=2&rotation=0&showTitle=false&size=414007&status=done&style=none&taskId=u744ea905-0660-460e-837f-dcfa7970bec&title=&width=748)

## 小结

到这里，这个项目基本结束，笔者共发表了三篇文章，分别涵盖了项目的三个关键步骤。这些步骤包括信息获取、目标信息下载并转义以及目标信息数据分析。本文通过简单的流程图为读者梳理。
在本文中，笔者对代码进行了更新，提供了更多参数和接口，并简单介绍了各参数，使得代码更加灵活，满足不同的需求。总而言之，通过这个项目的详细介绍和更新的代码，我希望能够帮助读者更好地理解和操作。
⭐️ 项目代码已及时更新至网盘，网盘链接获取请于评论区留言，若想及时获取，请关注公众号“凌小添”并回复关键词`数字化`，即可获数字化转型关键词分析成品资源。
如果你有任何问题或需要进一步的帮助，欢迎随时交流~