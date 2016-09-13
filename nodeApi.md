## 目前 api 在公司 110 测试机上  
转自 [iKrelve/KuaiHu](https://github.com/iKrelve/KuaiHu/blob/master/%E7%9F%A5%E4%B9%8E%E6%97%A5%E6%8A%A5API.md)
### 1. 最新消息
* URL: `/_api/news/latest`  
* 响应实例：

        {
            date: "20140523",
            stories: [
                {
                    title: "中国古代家具发展到今天有两个高峰，一个两宋一个明末（多图）",
                    ga_prefix: "052321",
                    images: [
                        "http://p1.zhimg.com/45/b9/45b9f057fc1957ed2c946814342c0f02.jpg"
                    ],
                    type: 0,
                    id: 3930445
                },
            ...
            ],
            top_stories: [
                {
                    title: "商场和很多人家里，竹制家具越来越多（多图）",
                    image: "http://p2.zhimg.com/9a/15/9a1570bb9e5fa53ae9fb9269a56ee019.jpg",
                    ga_prefix: "052315",
                    type: 0,
                    id: 3930883
                },
            ...
            ]
        }

* 分析：
    * `date` : 日期
    * `stories` : 当日新闻
        * `title` : 新闻标题
        * `images` : 图像地址（官方 API 使用数组形式。目前暂未有使用多张图片的情形出现，__曾见无__ `images` __属性的情况__，请在使用中注意 ）
        * `ga_prefix` : 供 Google Analytics 使用
        * `type` : 作用未知
        * `id` : `url` 与 `share_url` 中最后的数字（应为内容的 id）
        * `multipic` : 消息是否包含多张图片（仅出现在包含多图的新闻中）
    * `top_stories` : 界面顶部 ViewPager 滚动显示的显示内容（子项格式同上）
