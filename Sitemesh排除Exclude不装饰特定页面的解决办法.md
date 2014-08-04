<div id="main">
	

	<div class="post">
		<h2>
			<a id="cb_post_title_url" href="http://www.cnblogs.com/Mainz/archive/2012/08/17/2644502.html">Sitemesh排除Exclude不装饰特定页面的解决办法</a>
		</h2>
		<div class="postText"><div id="cnblogs_post_body"><p>有时候项目中有些文件不需要Sitemesh装饰，例如Error.htm, Error.jsp, OnlineHelp.htm等等。但是用Sitemesh的Exclude不管用，用Printable也不管用：</p><p><img alt="" src="http://images.cnblogs.com/cnblogs_com/mainz/dfdf3.png" height="64" width="326">&nbsp;</p><p>因为Sitemesh装饰的排除路径是虚拟路径而非实际路径。Sitemesh是根据URL来进行装饰Decoration的。最后的解决办法是：如果我们不想让Sitemesh对OnlineHelp.htm进行装饰，那就在这个文件的头加上这个：<br></p><p><img alt="" src="http://images.cnblogs.com/cnblogs_com/mainz/3fdsdfs.png" height="65" width="761">&nbsp;</p><p>&nbsp;然后在decorators.xml里面配置一下：</p><p><img alt="" src="http://images.cnblogs.com/cnblogs_com/mainz/3dffddf2.png" height="99" width="463">&nbsp;</p><p>最后，确定你的sitemesh.xml配置了meta：</p><p><img alt="" src="http://images.cnblogs.com/cnblogs_com/mainz/s3f.png" height="113" width="831" style="width: 824px;">&nbsp;</p><p>这样果然不会被装饰了。 参考<a target="_blank" href="http://stackoverflow.com/questions/5227123/is-it-possible-to-define-a-decorator-directly-in-a-jsp-with-sitemesh">StackOverflow</a>.<br></p><p>&nbsp;</p><p><img alt="" src="http://images.cnblogs.com/cnblogs_com/mainz/ed3.png" height="749" width="733">&nbsp;</p><p>&nbsp;</p></div><div id="MySignature"></div>
<div class="clear"></div>
<div id="blog_post_info_block">
<div id="BlogPostCategory">分类: <a href="http://www.cnblogs.com/Mainz/category/371899.html">Java</a></div>
<div id="EntryTag">标签: <a href="http://www.cnblogs.com/Mainz/tag/Java/">Java</a></div>
<div id="blog_post_info"><div id="green_channel">
绿色通道：
<a href="javascript:void(0);" id="green_channel_digg" onclick="DiggIt(2644502,cb_blogId,1);green_channel_success(this,'谢谢推荐！');">好文要顶</a>
<a id="green_channel_follow" onclick="c_follow();" href="javascript:void(0);">关注我</a>
<a id="green_channel_favorite" onclick="AddToWz(cb_entryId);return false;" href="javascript:void(0);">收藏该文</a><a id="green_channel_contact" href="http://space.cnblogs.com/msg/send/Mainz" target="_blank">与我联系</a>
<a id="green_channel_weibo" href="javascript:void(0);" title="分享至新浪微博" onclick="ShareToTsina()"><img src="http://static.cnblogs.com/images/icon_weibo_24.png" alt=""></a>
</div>
<div id="author_profile">
<div id="author_profile_info" class="author_profile_info">
<a href="http://home.cnblogs.com/u/Mainz/" target="_blank"><img src="http://pic.cnitblog.com/face/28306/20140511162658.png" class="author_avatar" alt=""></a>
<div id="author_profile_detail" class="author_profile_info">
<a href="http://home.cnblogs.com/u/Mainz/">Mainz</a><br>
<a href="http://home.cnblogs.com/u/Mainz/followees">关注 - 19</a><br>
<a href="http://home.cnblogs.com/u/Mainz/followers">粉丝 - 710</a>
</div>
</div>
<div class="clear"></div>
<div id="author_profile_honor">荣誉：<a href="http://www.cnblogs.com/expert/" target="_blank">推荐博客</a></div>
<div id="author_profile_follow">
    <a href="javascript:void(0);" onclick="c_follow();return false;">+加关注</a>
</div>
</div>
<div id="div_digg">										
    <div class="diggit" onclick="votePost(2644502,'Digg')">
        <span class="diggnum" id="digg_count">0</span>
    </div>
	<div class="buryit" onclick="votePost(2644502,'Bury')"> 
		<span class="burynum" id="bury_count">0</span>
	</div>
	<div class="clear"></div>	
	<div class="diggword" id="digg_tips">
    (请您对文章做出评价)
    </div>	
</div>
</div>
<div class="clear"></div>
<div id="post_next_prev"><a href="http://www.cnblogs.com/Mainz/archive/2012/08/11/2633702.html" class="p_n_p_prefix">« </a> 上一篇：<a href="http://www.cnblogs.com/Mainz/archive/2012/08/11/2633702.html" title="发布于2012-08-11 15:41">Java系的几种WebServer和ApplicationServer</a><br><a href="http://www.cnblogs.com/Mainz/archive/2012/08/18/2645445.html" class="p_n_p_prefix">» </a> 下一篇：<a href="http://www.cnblogs.com/Mainz/archive/2012/08/18/2645445.html" title="发布于2012-08-18 14:44">为什么绝大多数创业公司活不过5年？</a><br></div>
</div>

</div>
		<p class="postfoot">
			posted on <span id="post-date">2012-08-17 18:09</span> <a href="http://www.cnblogs.com/Mainz/">Mainz</a> 阅读(<span id="post_view_count">658</span>) 评论(<span id="post_comment_count">1</span>)  <a href="http://i.cnblogs.com/EditPosts.aspx?postid=2644502" rel="nofollow">编辑</a> <a href="#" onclick="AddToWz(2644502);return false;">收藏</a>
		</p>
	</div>
	<script type="text/javascript">var allowComments=true,isLogined=false,cb_blogId=31859,cb_entryId=2644502,cb_blogApp=currentBlogApp,cb_blogUserGuid='76883d0b-63cf-dd11-9e4d-001cf0cd104b',cb_entryCreatedDate='2012/8/17 18:09:00';loadViewCount(cb_entryId);</script>
	
	<a name="!comments"></a><div id="blog-comments-placeholder"><div id="comments_pager_top"></div>
<a name="评论"></a>
<div id="comments">
<h3>评论</h3>
	
	
			<h4>
				<a href="#2857082" class="layer">#1楼</a><a name="2857082" id="comment_anchor_2857082"></a><span id="comment-maxId" style="display:none;">2857082</span><span id="comment-maxDate" style="display:none;">2014/1/9 19:52:18</span>
					<span>
						 <span class="comment_date">2014-01-09 19:52</span>
					</span>
				<a id="a_comment_author_2857082" href="http://www.cnblogs.com/imxuniu/" target="_blank">徐牛</a> <a href="http://space.cnblogs.com/msg/send/%e5%be%90%e7%89%9b" title="发送站内短消息" class="sendMsg2This">&nbsp;</a>
			</h4>
			<p>
				</p><div id="comment_body_2857082" class="blog_comment_body">使用了&lt;meta /&gt;标签之后报错：<br><div><div id="highlighter_386929" class="syntaxhighlighter collapsed  java"><div class="toolbar"><span><a href="#" class="toolbar_item command_expandSource expandSource">+ View Code</a></span><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2">1</div><div class="line number2 index1 alt1">2</div><div class="line number3 index2 alt2">3</div><div class="line number4 index3 alt1">4</div><div class="line number5 index4 alt2">5</div><div class="line number6 index5 alt1">6</div><div class="line number7 index6 alt2">7</div><div class="line number8 index7 alt1">8</div><div class="line number9 index8 alt2">9</div><div class="line number10 index9 alt1">10</div><div class="line number11 index10 alt2">11</div><div class="line number12 index11 alt1">12</div><div class="line number13 index12 alt2">13</div><div class="line number14 index13 alt1">14</div><div class="line number15 index14 alt2">15</div><div class="line number16 index15 alt1">16</div><div class="line number17 index16 alt2">17</div><div class="line number18 index17 alt1">18</div><div class="line number19 index18 alt2">19</div><div class="line number20 index19 alt1">20</div><div class="line number21 index20 alt2">21</div><div class="line number22 index21 alt1">22</div><div class="line number23 index22 alt2">23</div><div class="line number24 index23 alt1">24</div><div class="line number25 index24 alt2">25</div><div class="line number26 index25 alt1">26</div><div class="line number27 index26 alt2">27</div><div class="line number28 index27 alt1">28</div><div class="line number29 index28 alt2">29</div><div class="line number30 index29 alt1">30</div><div class="line number31 index30 alt2">31</div><div class="line number32 index31 alt1">32</div><div class="line number33 index32 alt2">33</div><div class="line number34 index33 alt1">34</div><div class="line number35 index34 alt2">35</div><div class="line number36 index35 alt1">36</div><div class="line number37 index36 alt2">37</div><div class="line number38 index37 alt1">38</div><div class="line number39 index38 alt2">39</div><div class="line number40 index39 alt1">40</div><div class="line number41 index40 alt2">41</div><div class="line number42 index41 alt1">42</div><div class="line number43 index42 alt2">43</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="java plain">严重: Unhandled exception occurred whilst decorating page</code></div><div class="line number2 index1 alt1"><code class="java plain">java.lang.IllegalArgumentException</code></div><div class="line number3 index2 alt2"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.catalina.webresources.AbstractResourceSet.checkPath(AbstractResourceSet.java:</code><code class="java value">41</code><code class="java plain">)</code></div><div class="line number4 index3 alt1"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.catalina.webresources.DirResourceSet.getResource(DirResourceSet.java:</code><code class="java value">91</code><code class="java plain">)</code></div><div class="line number5 index4 alt2"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.catalina.webresources.StandardRoot.getResourceInternal(StandardRoot.java:</code><code class="java value">176</code><code class="java plain">)</code></div><div class="line number6 index5 alt1"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.catalina.webresources.CachedResource.validate(CachedResource.java:</code><code class="java value">62</code><code class="java plain">)</code></div><div class="line number7 index6 alt2"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.catalina.webresources.Cache.getResource(Cache.java:</code><code class="java value">80</code><code class="java plain">)</code></div><div class="line number8 index7 alt1"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.catalina.webresources.StandardRoot.getResource(StandardRoot.java:</code><code class="java value">163</code><code class="java plain">)</code></div><div class="line number9 index8 alt2"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.catalina.core.StandardContext.getRealPath(StandardContext.java:</code><code class="java value">4516</code><code class="java plain">)</code></div><div class="line number10 index9 alt1"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.catalina.core.ApplicationContext.getRealPath(ApplicationContext.java:</code><code class="java value">398</code><code class="java plain">)</code></div><div class="line number11 index10 alt2"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.catalina.core.ApplicationContextFacade.getRealPath(ApplicationContextFacade.java:</code><code class="java value">335</code><code class="java plain">)</code></div><div class="line number12 index11 alt1"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at com.opensymphony.module.sitemesh.mapper.FileDecoratorMapper.getNamedDecorator(FileDecoratorMapper.java:</code><code class="java value">48</code><code class="java plain">)</code></div><div class="line number13 index12 alt2"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at com.opensymphony.module.sitemesh.mapper.AbstractDecoratorMapper.getNamedDecorator(AbstractDecoratorMapper.java:</code><code class="java value">50</code><code class="java plain">)</code></div><div class="line number14 index13 alt1"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at com.opensymphony.module.sitemesh.mapper.AbstractDecoratorMapper.getNamedDecorator(AbstractDecoratorMapper.java:</code><code class="java value">50</code><code class="java plain">)</code></div><div class="line number15 index14 alt2"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at com.opensymphony.module.sitemesh.mapper.AbstractDecoratorMapper.getNamedDecorator(AbstractDecoratorMapper.java:</code><code class="java value">50</code><code class="java plain">)</code></div><div class="line number16 index15 alt1"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at com.opensymphony.module.sitemesh.mapper.PageDecoratorMapper.getByProperty(PageDecoratorMapper.java:</code><code class="java value">70</code><code class="java plain">)</code></div><div class="line number17 index16 alt2"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at com.opensymphony.module.sitemesh.mapper.PageDecoratorMapper.getDecorator(PageDecoratorMapper.java:</code><code class="java value">62</code><code class="java plain">)</code></div><div class="line number18 index17 alt1"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at com.opensymphony.module.sitemesh.mapper.AbstractDecoratorMapper.getDecorator(AbstractDecoratorMapper.java:</code><code class="java value">45</code><code class="java plain">)</code></div><div class="line number19 index18 alt2"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at com.opensymphony.module.sitemesh.mapper.InlineDecoratorMapper.getDecorator(InlineDecoratorMapper.java:</code><code class="java value">41</code><code class="java plain">)</code></div><div class="line number20 index19 alt1"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at com.opensymphony.sitemesh.compatability.DecoratorMapper2DecoratorSelector.selectDecorator(DecoratorMapper2DecoratorSelector.java:</code><code class="java value">30</code><code class="java plain">)</code></div><div class="line number21 index20 alt2"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at com.opensymphony.sitemesh.webapp.SiteMeshFilter.doFilter(SiteMeshFilter.java:</code><code class="java value">83</code><code class="java plain">)</code></div><div class="line number22 index21 alt1"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:</code><code class="java value">241</code><code class="java plain">)</code></div><div class="line number23 index22 alt2"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:</code><code class="java value">208</code><code class="java plain">)</code></div><div class="line number24 index23 alt1"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.logging.log4j.core.web.Log4jServletFilter.doFilter(Log4jServletFilter.java:</code><code class="java value">66</code><code class="java plain">)</code></div><div class="line number25 index24 alt2"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:</code><code class="java value">241</code><code class="java plain">)</code></div><div class="line number26 index25 alt1"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:</code><code class="java value">208</code><code class="java plain">)</code></div><div class="line number27 index26 alt2"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.catalina.core.StandardWrapperValve.invoke(StandardWrapperValve.java:</code><code class="java value">221</code><code class="java plain">)</code></div><div class="line number28 index27 alt1"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.catalina.core.StandardContextValve.__invoke(StandardContextValve.java:</code><code class="java value">107</code><code class="java plain">)</code></div><div class="line number29 index28 alt2"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.catalina.core.StandardContextValve.invoke(StandardContextValve.java)</code></div><div class="line number30 index29 alt1"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.catalina.authenticator.AuthenticatorBase.invoke(AuthenticatorBase.java:</code><code class="java value">504</code><code class="java plain">)</code></div><div class="line number31 index30 alt2"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.catalina.core.StandardHostValve.__invoke(StandardHostValve.java:</code><code class="java value">155</code><code class="java plain">)</code></div><div class="line number32 index31 alt1"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.catalina.core.StandardHostValve.invoke(StandardHostValve.java)</code></div><div class="line number33 index32 alt2"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.catalina.valves.ErrorReportValve.invoke(ErrorReportValve.java:</code><code class="java value">76</code><code class="java plain">)</code></div><div class="line number34 index33 alt1"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.catalina.valves.AccessLogValve.invoke(AccessLogValve.java:</code><code class="java value">934</code><code class="java plain">)</code></div><div class="line number35 index34 alt2"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.catalina.core.StandardEngineValve.invoke(StandardEngineValve.java:</code><code class="java value">90</code><code class="java plain">)</code></div><div class="line number36 index35 alt1"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.catalina.connector.CoyoteAdapter.service(CoyoteAdapter.java:</code><code class="java value">515</code><code class="java plain">)</code></div><div class="line number37 index36 alt2"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.coyote.http11.AbstractHttp11Processor.process(AbstractHttp11Processor.java:</code><code class="java value">1012</code><code class="java plain">)</code></div><div class="line number38 index37 alt1"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.coyote.AbstractProtocol$AbstractConnectionHandler.process(AbstractProtocol.java:</code><code class="java value">642</code><code class="java plain">)</code></div><div class="line number39 index38 alt2"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.coyote.http11.Http11NioProtocol$Http11ConnectionHandler.process(Http11NioProtocol.java:</code><code class="java value">223</code><code class="java plain">)</code></div><div class="line number40 index39 alt1"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.tomcat.util.net.NioEndpoint$SocketProcessor.doRun(NioEndpoint.java:</code><code class="java value">1597</code><code class="java plain">)</code></div><div class="line number41 index40 alt2"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at org.apache.tomcat.util.net.NioEndpoint$SocketProcessor.run(NioEndpoint.java:</code><code class="java value">1555</code><code class="java plain">)</code></div><div class="line number42 index41 alt1"><code class="java spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="java plain">at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:</code><code class="java value">1145</code><code class="java plain">)</code></div><div class="line number43 index42 alt2"><code class="java spaces">&nbsp;&nbsp;&nbsp;</code>&nbsp;</div></div></td></tr></tbody></table></div></div><br>去掉&lt;/meta&gt;标签之后就好了；<br><br>而且在被装饰页中用&lt;s:action&gt;只会显示action的结果，原网页内容就没有了。</div><div class="comment_vote"><a href="javascript:void(0);" class="comment_digg" onclick="return voteComment(2857082,'Digg',this)">支持(0)</a><a href="javascript:void(0);" class="comment_bury" onclick="return voteComment(2857082,'Bury',this)">反对(0)</a></div>
				&nbsp;&nbsp;<span class="comment_actions"></span>
			<p></p>
		
</div><div id="comments_pager_bottom"></div></div><script type="text/javascript">var commentManager = new blogCommentManager();commentManager.renderComments(0);</script>
<div id="comment_form" class="commentform">
<a name="commentform"></a>
<div id="divCommentShow"></div>
<div id="comment_nav"><span id="span_refresh_tips"></span><a href="javascript:void(0);" id="lnk_RefreshComments" onclick="return RefreshCommentList();">刷新评论</a><a href="#" onclick="return RefreshPage();">刷新页面</a><a href="#top">返回顶部</a></div>
<div id="comment_form_container"><div class="login_tips">注册用户登录后才能发表评论，请 <a rel="nofollow" href="javascript:void(0);" class="underline" onclick="return login('commentform');">登录</a> 或 <a rel="nofollow" href="javascript:void(0);" class="underline" onclick="return register();">注册</a>，<a href="http://www.cnblogs.com">访问</a>网站首页。</div></div>
<div class="ad_text_commentbox" id="ad_text_under_commentbox"></div>
<div id="site_nav_under"><a href="http://www.cnblogs.com/" target="_blank" title="开发者的网上家园">博客园首页</a><a href="http://q.cnblogs.com/" target="_blank" title="程序员问答社区">博问</a><a href="http://news.cnblogs.com/" target="_blank" title="IT新闻">新闻</a><a href="http://home.cnblogs.com/ing/" target="_blank">闪存</a><a href="http://job.cnblogs.com/" target="_blank">程序员招聘</a><a href="http://kb.cnblogs.com/" target="_blank">知识库</a></div>
<div id="opt_under_post"></div>
<script type="text/javascript">
    var enableGoogleAd = true;var googletag = googletag || {};googletag.cmd = googletag.cmd || [];
    fixPostBodyFormat();
</script>
<div id="ad_under_post_holder">
<script type="text/javascript">
    var googletag = googletag || {};
    googletag.cmd = googletag.cmd || [];
    (function () {
        var gads = document.createElement('script');
        gads.async = true;
        gads.type = 'text/javascript';
        var useSSL = 'https:' == document.location.protocol;
        gads.src = (useSSL ? 'https:' : 'http:') +'//www.googletagservices.com/tag/js/gpt.js';
        var node = document.getElementsByTagName('script')[0];
        node.parentNode.insertBefore(gads, node);
    })();
</script>
<script type="text/javascript">
    try {
        googletag.cmd.push(function () {
            googletag.defineSlot('/1090369/cnblogs_blogpost_C1_sitehome', [300, 250], 'div-gpt-ad-1346480159711-0').addService(googletag.pubads());
            googletag.pubads().enableSingleRequest();
            googletag.enableServices();
        });
    } catch (e) { }
</script>
<div id="google_ad_c1" class="c_ad_block">
    <div id="div-gpt-ad-1346480159711-0" style="width:300px; height:250px;">
    <script type="text/javascript">
    try{
        googletag.cmd.push(function () { googletag.display('div-gpt-ad-1346480159711-0'); });
    } catch (e) { }
    </script>
    <div id="google_ads_iframe_/1090369/cnblogs_blogpost_C1_sitehome_0__container__" style="border: 0pt none;"><iframe id="google_ads_iframe_/1090369/cnblogs_blogpost_C1_sitehome_0" name="google_ads_iframe_/1090369/cnblogs_blogpost_C1_sitehome_0" width="300" height="250" scrolling="no" marginwidth="0" marginheight="0" frameborder="0" src="javascript:&quot;<html><body style='background:transparent'></body></html>&quot;" style="border: 0px; vertical-align: bottom;"></iframe></div><iframe id="google_ads_iframe_/1090369/cnblogs_blogpost_C1_sitehome_0__hidden__" name="google_ads_iframe_/1090369/cnblogs_blogpost_C1_sitehome_0__hidden__" width="0" height="0" scrolling="no" marginwidth="0" marginheight="0" frameborder="0" src="javascript:&quot;<html><body style='background:transparent'></body></html>&quot;" style="border: 0px; vertical-align: bottom; visibility: hidden; display: none;"></iframe></div>
</div>
</div>
<div id="blog_news_kb"><div class="itnews c_ad_block"><b>最新IT新闻</b>:<br> ·  <a href="http://news.cnblogs.com/n/500692/" target="_blank">阿里巴巴IPO前夕在美疯狂投资 搅局硅谷创业圈</a><br> ·  <a href="http://news.cnblogs.com/n/500691/" target="_blank">昆山爆炸致富士康停工 或影响iPhone 6、小米4等生产</a><br> ·  <a href="http://news.cnblogs.com/n/500690/" target="_blank">微软注册Sway.com域名及商标 有望推出新CDN服务</a><br> ·  <a href="http://news.cnblogs.com/n/500689/" target="_blank">易观发布手机购物报告：天猫+淘宝把持85%市场</a><br> ·  <a href="http://news.cnblogs.com/n/500688/" target="_blank">我自找的，开除我吧</a><br>» <a href="http://news.cnblogs.com/" title="IT新闻" target="_blank">更多新闻...</a></div><div class="itnews c_ad_block" id="kb_block"><b>最新知识库文章</b>:<br><div id="kb_recent"> ·  <a href="http://kb.cnblogs.com/page/214852/" target="_blank">你知道吗？Web的26项基本概念和技术</a><br> ·  <a href="http://kb.cnblogs.com/page/214673/" target="_blank">应用开发的美学之道</a><br> ·  <a href="http://kb.cnblogs.com/page/214562/" target="_blank">如何在网页中使用留白</a><br> ·  <a href="http://kb.cnblogs.com/page/214618/" target="_blank">SQL/NoSQL两大阵营激辩：谁更适合大数据</a><br> ·  <a href="http://kb.cnblogs.com/page/214250/" target="_blank">如何获取（GET）一杯咖啡——星巴克REST案例分析</a><br></div>» <a href="http://kb.cnblogs.com/" target="_blank">更多知识库文章...</a></div></div>
<div id="HistoryToday" class="c_ad_block"><b>历史上的今天:</b><br>2009-08-17 <a href="http://www.cnblogs.com/Mainz/archive/2009/08/17/1548059.html">调试JavaScript错误的有效方法 - 利用firebug</a><br>2009-08-17 <a href="http://www.cnblogs.com/Mainz/archive/2009/08/17/1547938.html">让网站支持RSS订阅</a><br></div>
<script type="text/javascript">
$(function () {
    loadNewsAndKb();
    loadBlogSignature();
    LoadPostInfoBlock(cb_blogId, cb_entryId, cb_blogApp, cb_blogUserGuid);
    GetPrevNextPost(cb_entryId, cb_blogId, cb_entryCreatedDate);
    loadOptUnderPost();
    GetHistoryToday(cb_blogId, cb_blogApp, cb_entryCreatedDate);
    $.ajax({ url: 'http://counter.cnblogs.com/blog/post/' + cb_entryId, type: 'get', dataType: 'script', cache: true });
});
</script>
</div>

</div>