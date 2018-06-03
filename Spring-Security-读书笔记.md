
# Spring Security是什么?

Spring Security 提供了基于javaEE的企业应有个你软件全面的安全服务。这里特别强调支持使用SPring框架构件的项目，Spring框架是企业软件开发javaEE方案的领导者。如果你还没有使用Spring来开发企业应用程序，我们热忱的鼓励你仔细的看一看。熟悉Spring特别是一来注入原理两帮助你更快更方便的使用Spring Security。

人们使用Spring Secruity的原因有很多，单大部分都发现了javaEE的Servlet规范或EJB规范中的安全功能缺乏典型企业应用场景所需的深度。提到这些规范，重要的是要认识到他们在WAR或EAR级别无法移植。因此如果你更换服务器环境，这里有典型的大量工作去重新配置你的应用程序员安全到新的目标环境。使用Spring Security 解决了这些问题，也为你提供许多其他有用的，可定制的安全功能。

正如你可能知道的两个应用程序的两个主要区域是“认证”和“授权”（或者访问控制）。这两个主要区域是Spring Security 的两个目标。“认证”，是建立一个他声明的主题的过程（一个“主体”一般是指用户，设备或一些可以在你的应用程序中执行动作的其他系统）。“授权”指确定一个主体是否允许在你的应用程序执行一个动作的过程。为了抵达需要授权的店，主体的身份已经有认证过程建立。这个概念是通用的而不只在Spring Security中。

在身份验证层，Spring Security 的支持多种认证模式。这些验证绝大多数都是要么由第三方提供，或由相关的标准组织，如互联网工程任务组开发。另外Spring Security 提供自己的一组认证功能。具体而言，Spring Security 目前支持所有这些技术集成的身份验证：

    HTTP BASIC 认证头 (基于 IETF RFC-based 标准)

    HTTP Digest 认证头 ( IETF RFC-based 标准)

    HTTP X.509 客户端证书交换 ( IETF RFC-based 标准)

    LDAP (一个非常常见的方法来跨平台认证需要, 尤其是在大型环境)

    Form-based authentication (用于简单的用户界面)

    OpenID 认证

    Authentication based on pre-established request headers (such as Computer Associates Siteminder) 根据预先建立的请求有进行验证

    JA-SIG Central Authentication Service (CAS，一个开源的SSO系统 )

    Transparent authentication context propagation for Remote Method Invocation (RMI) and HttpInvoker (Spring远程协议)

    Automatic "remember-me" authentication (你可以勾选一个框以避免预定的时间段再认证)

    Anonymous authentication (让每一个未经验证的访问自动假设为一个特定的安全标识)

    Run-as authentication (在一个访问应该使用不同的安全标识时非常有用)

    Java Authentication and Authorization Service (JAAS)

    JEE container autentication (所以如果愿你以可以任然使用容器管理的认证)

    Kerberos

    Java Open Source Single Sign On (JOSSO) *

    OpenNMS Network Management Platform *

    AppFuse *

    AndroMDA *

    Mule ESB *

    Direct Web Request (DWR) *

    Grails *

    Tapestry *

    JTrac *

    Jasypt *

    Roller *

    Elastic Path *

    Atlassian Crowd *

    Your own authentication systems (see below)

    表示由第三方提供
# Getting Spring Security

你可以通过几种方式获取Spring Security。你可以从 Spring Security 页面下载一个分发包。从Maven库下载分离的jar文件。另外你也可以从源代码自己编译

# Java配置和表单登录

你可能会想知道系统提示您登录表单从哪里来的，因为我们都没有提供任何的HTML或JSP文件。由于Spring Security的默认配置并没有明确设定一个登录页面的URL，Spring Security自动生成一个，基于这个功能被启用，使用默认URL处理登录的提交内容，登录后跳转的URL等等。

自动生成的登录页面可以方便应用的快速启动和运行，大多数应用程序都需要提供自己的登录页面。要做到这一点，我们可以更新我们的配置，如下所示：

 <pre><code>protected void configure(HttpSecurity http) throws Exception {
 	http
	        .authorizeRequests()
 			.anyRequest().authenticated()
 			.and()
 		.formLogin()
 			.loginPage("/login") 
 			.permitAll();        
 }</code></pre>

	指定登录页的路径
	我们必须允许所有用户访问我们的登录页（例如为验证的用户），这个formLogin().permitAll()方法允许基于表单登录的所有的URL的所有用户的访问。

一个我么当前配置使用的JSP实现的页面如下：
	下面这个登陆页是我们的当前配置，如果不符合我们的要求我们可以很容易的更新我们的配置。

 <pre><code>
> <c:url value="/login" var="loginUrl"/>
> <form action="${loginUrl}" method="post">       
> 	<c:if test="${param.error != null}">        
> 		<p>
> 			Invalid username and password.
> 		</p>
> 	</c:if>
> 	<c:if test="${param.logout != null}">       
> 		<p>
> 			You have been logged out.
> 		</p>
> 	</c:if>
> 	<p>
> 		<label for="username">Username</label>
> 		<input type="text" id="username" name="username"/>	
> 	</p>
> 	<p>
> 		<label for="password">Password</label>
> 		<input type="password" id="password" name="password"/>	
> 	</p>
> 	<input type="hidden"                        
> 		name="${_csrf.parameterName}"
> 		value="${_csrf.token}"/>
> 	<button type="submit" class="btn">Log in</button>
> </form>

 </code></pre>
	* 一个POST请求到/login用来验证用户
* 	如果参数有error, 验证尝试失败
* 	如果请求蚕食logout存在则登出
* 	登录名参数必须被命名为username
* 	密码参数必须被命名为password
* 	CSRF参数，了解更多查阅后续 包括CSRF令牌 和Cross Site Request Forgery (CSRF) 相关章节
# 验证请求

我们的例子中要求用户进行身份验证并且在我们应用程序的每个URL这样做。我么你可以通过给http.authorizeRequests()添加多个子节点来指定多个定制需求到我们的URL。例如：
<pre><code>
protected void configure(HttpSecurity http) throws Exception {
	http
		.authorizeRequests()                                                                
			.antMatchers("/resources/**", "/signup", "/about").permitAll()                  
			.antMatchers("/admin/**").hasRole("ADMIN")                                      
			.antMatchers("/db/**").access("hasRole('ADMIN') and hasRole('DBA')")            
			.anyRequest().authenticated()                                                   
			.and()
		// ...
		.formLogin();
}
</code></pre>
	* http.authorizeRequests()方法有多个子节点，每个macher按照他们的声明顺序执行。
* 	我们指定任何用户都可以通过访问的多个URL模式。任何用户都可以访问URL以"/resources/", equals "/signup", 或者 "/about"开头的URL。
* 	以 "/admin/" 开头的URL只能由拥有 "ROLE_ADMIN"角色的用户访问。请注意我们使用 hasRole 方法，没有使用 "ROLE_" 前缀.
* 	任何以"/db/" 开头的URL需要用户同时具有 "ROLE_ADMIN" 和 "ROLE_DBA"。和上面一样我们的 hasRole 方法也没有使用 "ROLE_" 前缀.
* 	尚未匹配的任何URL要求用户进行身份验证

# 处理退出

当使用WebSecurityConfigurerAdapter, 注销功能会自动应用。默认是访问URL`/logout`将注销登陆的用户：

    使HTTP Session 无效

    清楚所有已经配置的 RememberMe 认证

    清除SecurityContextHolder

    跳转到 /login?logout

和登录功能类似，你也有不同的选项来定制你的注销功能：
<pre><code>
protected void configure(HttpSecurity http) throws Exception {
	http
		.logout()                                                                
			.logoutUrl("/my/logout")                                                 
			.logoutSuccessUrl("/my/index")                                           
			.logoutSuccessHandler(logoutSuccessHandler)                              
			.invalidateHttpSession(true)                                             
			.addLogoutHandler(logoutHandler)                                         
			.deleteCookies(cookieNamesToClear)                                       
			.and()
		...
}
</code></pre>
	* 提供注销支持，使用WebSecurityConfigurerAdapter会自动被应用。
* 	设置触发注销操作的URL (默认是/logout). 如果CSRF内启用（默认是启用的）的话这个请求的方式被限定为POST。 请查阅相关信息 JavaDoc相关信息.
* 	注销之后跳转的URL。默认是/login?logout。具体查看 the JavaDoc文档.
* 	让你设置定制的 LogoutSuccessHandler。如果指定了这个选项那么logoutSuccessUrl()的设置会被忽略。请查阅 JavaDoc文档.
* 	指定是否在注销时让HttpSession无效。 默认设置为 true。 在内部配置SecurityContextLogoutHandler选项。 请查阅 JavaDoc文档.
* 	添加一个LogoutHandler.默认SecurityContextLogoutHandler会被添加为最后一个LogoutHandler。
* 	允许指定在注销成功时将移除的cookie。这是一个现实的添加一个CookieClearingLogoutHandler的快捷方式。