## Introduction

Spring Web MVC is a module within spring which deals with developing web applications ( including rest api's ).

## Basics
- Front Controller pattern using Dispatcher Servlet

```java
<!-- The front controller of this Spring Web application, responsible for handling all application requests -->
	<servlet>
		<servlet-name>springDispatcherServlet</servlet-name>
		<servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
		<init-param>
			<param-name>contextConfigLocation</param-name>
			<param-value>/WEB-INF/appContext.xml</param-value>
		</init-param>
		<load-on-startup>1</load-on-startup>
	</servlet>

	<!-- Map all requests to the DispatcherServlet for handling -->
	<servlet-mapping>
		<servlet-name>springDispatcherServlet</servlet-name>
		<url-pattern>*.do</url-pattern>
	</servlet-mapping>
```
- Controllers can be created by implementing interfaces Spring web mvc provides, Eg : Controller. However, this requires handlerMapping to map URL's to Controllers in bean xml.
- Easy for development using Annotation driven pattern

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:context="http://www.springframework.org/schema/context"
	xmlns:mvc="http://www.springframework.org/schema/mvc"
	xmlns:p="http://www.springframework.org/schema/p"
	xsi:schemaLocation="http://www.springframework.org/schema/mvc http://www.springframework.org/schema/mvc/spring-mvc-3.2.xsd
		http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
		http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-3.2.xsd">


	<mvc:annotation-driven></mvc:annotation-driven>
	
	<context:component-scan base-package="com.experiment"></context:component-scan>
	
	<bean id="users" class="java.util.ArrayList" scope="singleton"></bean>
	
	<bean id = "viewresolver" class="org.springframework.web.servlet.view.InternalResourceViewResolver" p:prefix="/WEB-INF/jsp/" p:suffix=".jsp">
	</bean>

</beans>
```

- View resolvers which map the outcome from controller to actual jsp files ( InternalResourceViewResolver in above example )
- Controllers handle the mapping of urls
```java

package com.experiment;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.Map;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;
import org.springframework.web.servlet.ModelAndView;

@Controller()
@RequestMapping(value="/users")
public class UserController {

	@Autowired
	public ArrayList<User> users;
	
	@RequestMapping(method = {RequestMethod.GET})
	public ModelAndView getUsers(){
		Map<String,Object> map  = new HashMap<String,Object>();
		map.put("users", users);
		return new ModelAndView("userlist",map);
	}
	
	@ModelAttribute(value="user")
	public User getuser() {
		return new User();
	}
	
	@RequestMapping(value="/add",method= RequestMethod.POST,consumes = {"application/x-www-form-urlencoded" })
	public String add(@ModelAttribute("user") User user){
		users.add(user);
		System.out.println(user.getDob());
		return "redirect:/users.do";
	}
}

```

- RequestMapping annotation is the heart of spring web mvc
- Methods marked with RequestMapping could have a variety of parameters, Eg; it could accept HttpServletRequest to receive the request object. It could return a Model or ModelAndView
- RequestMapping can be mapped with variety of patterns Eg: path, query params, headers, consumes ( content type ), http method etc..
- The java libraries normally required for development is servlet-api, jtl and spring-webmvc
- Below JSTL libraries are loaded too.
```java
<%@page import="java.util.ArrayList"%>
<%@page import="com.experiment.User"%>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>
<%@ taglib prefix="form" uri="http://www.springframework.org/tags/form"%>
```
- @ModelAttribute is a means of getting postdata to the controller as object.
- A form with commandName which equals to name of a model attribute is required as shown below

```html
<form:form commandName="user" name="createuserform" method="POST"
		action="${pageContext.request.contextPath}/users/add.do">
	<table class="border" cellpadding="10">
		<tr>
			<td class="td"><b>FirstName:</b></td>
			<td class="td"><form:input path="firstName" /><font
				style="color: #C11B17;"><form:errors path="firstName"/></font></td>
		</tr>
		<tr>
			<td class="td"><b>LastName:</b></td>
			<td class="td"><form:input path="lastName" /><font
				style="color: #C11B17;"><form:errors path="lastName"/></font></td>
		</tr>
		<tr>
			<td class="td"><b>Date of Birth:</b></td>
			<td class="td"><form:input path="dob" /><font
				style="color: #C11B17;"><form:errors path="dob"/></font></td>
		</tr>
		<tr>
			<td class="td" colspan="2"><input type="submit" value="Save" /></td>
		</tr>
	</table>
</form:form>
```

- The controller also should have a method marked for that named model attribute
```java
	
	@ModelAttribute(value="user")
	public User getuser() {
		return new User();
	}
```

- The object can be retrieved directly on the controller as shown below
```java
	@RequestMapping(value="/add",method= RequestMethod.POST,consumes = {"application/x-www-form-urlencoded" })
	public String add(@ModelAttribute("user") User user){
		users.add(user);
		System.out.println(user.getDob());
		return "redirect:/users.do";
	}
```

- Complex types like date will require @DateFormat annotation mapping
```java
package com.experiment;

import java.util.Date;

import org.springframework.format.annotation.DateTimeFormat;

public class User {

	public String firstName;
	public String lastName;
	
	@DateTimeFormat(pattern = "yyyy-MM-dd")
	public Date dob;
	
	public String getFirstName() {
		return firstName;
	}
	public void setFirstName(String firstName) {
		this.firstName = firstName;
	}
	public String getLastName() {
		return lastName;
	}
	public void setLastName(String lastName) {
		this.lastName = lastName;
	}
	public Date getDob() {
		return dob;
	}
	public void setDob(Date dob) {
		this.dob = dob;
	}
}

```