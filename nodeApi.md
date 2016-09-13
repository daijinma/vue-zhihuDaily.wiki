## 目前 api 在公司 110 测试机上  
数据源转自 [iKrelve/KuaiHu](https://github.com/iKrelve/KuaiHu/blob/master/%E7%9F%A5%E4%B9%8E%E6%97%A5%E6%8A%A5API.md)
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

### 2. 消息内容获取
* URL: `/_api/news/:id`  
* 使用在 `最新消息` 中获得的 `id`，拼接在 `/_api/news/` 后，得到对应消息 JSON 格式的内容
* 响应实例：

        {
            body: "<div class="main-wrap content-wrap">...</div>",
            image_source: "Yestone.com 版权图片库",
            title: "深夜惊奇 · 朋友圈错觉",
            image: "http://pic3.zhimg.com/2d41a1d1ebf37fb699795e78db76b5c2.jpg",
            share_url: "http://daily.zhihu.com/story/4772126",
            js: [ ],
            recommenders": [
                { "avatar": "http://pic2.zhimg.com/fcb7039c1_m.jpg" },
                { "avatar": "http://pic1.zhimg.com/29191527c_m.jpg" },
                { "avatar": "http://pic4.zhimg.com/e6637a38d22475432c76e6c9e46336fb_m.jpg" },
                { "avatar": "http://pic1.zhimg.com/bd751e76463e94aa10c7ed2529738314_m.jpg" },
                { "avatar": "http://pic1.zhimg.com/4766e0648_m.jpg" }
            ],
            ga_prefix: "050615",
            section": {
                "thumbnail": "http://pic4.zhimg.com/6a1ddebda9e8899811c4c169b92c35b3.jpg",
                "id": 1,
                "name": "深夜惊奇"
            },
            type: 0,
            id: 4772126,
            css: [
                "http://news.at.zhihu.com/css/news_qa.auto.css?v=1edab"
            ]
        }

* 分析：
    * `body` : HTML 格式的新闻
    * `image-source` : 图片的内容提供方。为了避免被起诉非法使用图片，在显示图片时最好附上其版权信息。
    * `title` : 新闻标题
    * `image` : 获得的图片同 `最新消息` 获得的图片分辨率不同。这里获得的是在文章浏览界面中使用的大图。
    * `share_url` : 供在线查看内容与分享至 SNS 用的 URL
    * `js` : 供手机端的 WebView(UIWebView) 使用
    * `recommenders` : 这篇文章的推荐者
    * `ga_prefix` : 供 Google Analytics 使用
    * `section` : 栏目的信息
        * `thumbnail` : 栏目的缩略图
        * `id` : 该栏目的 `id`
        * `name` : 该栏目的名称
    * `type` : 新闻的类型
    * `id` : 新闻的 id
    * `css` : 供手机端的 WebView(UIWebView) 使用
        * 可知，知乎日报的文章浏览界面利用 WebView(UIWebView) 实现

* __特别注意__  
    在较为特殊的情况下，知乎日报可能将某个主题日报的站外文章推送至知乎日报首页。  
    响应实例：

        {
            "theme_name": "电影日报",
            "title": "五分钟读懂明星的花样昵称：一美、法鲨……",
            "share_url": "http://daily.zhihu.com/story/3942319",
            "js": [],
            "ga_prefix": "052921",
            "editor_name": "邹波",
            "theme_id": 3,
            "type": 1,
            "id": 3942319,
            "css": [
                "http://news.at.zhihu.com/css/news_qa.6.css?v=b390f"
            ]
        }

    此时返回的 JSON 数据缺少 `body`，`iamge-source`，`image`，`js` 属性。多出 `theme_name`，`editor_name`，`theme_id` 三个属性。`type` 由 `0` 变为 `1`。