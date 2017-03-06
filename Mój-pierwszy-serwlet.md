By napisać swój pierwszy serwlet należy rozszerzyć klasę **GenericServlet** lub **HttpServlet**. Poniżej znajduje się przykład prostego Serwletu.

```java
package com.example.servlet;

import javax.servlet.GenericServlet;
import javax.servlet.ServletException;
import javax.servlet.ServletRequest;
import javax.servlet.ServletResponse;
import java.io.IOException;
import java.io.PrintWriter;
import java.util.Enumeration;


public class BaseServlet extends GenericServlet {

    @Override
    public void service(ServletRequest servletRequest, ServletResponse servletResponse) throws ServletException, IOException {
        servletResponse.setContentType("text/html");
        String serverName = servletRequest.getServerName();
        PrintWriter pw =  servletResponse.getWriter();
        pw.println("<h1>Hello from Base Servlet Class</h1>");
        pw.println("<p>Server name: "+ serverName + "</p>");

        Enumeration e = servletRequest.getParameterNames();

        while(e.hasMoreElements()) {
            String pname = (String)e.nextElement();
            pw.println(pname + " = ");
            String pvalue = servletRequest.getParameter(pname);
            pw.println(pvalue +"<br>");
        }
        pw.close();
    }
}
```

Ten prosty Serwlet w metodzie service pobiera parametry z żądania i jako odpowiedź wysyła dokument http, w którym zapisaliśmy poszczególne parametry żądania oraz jego wartości. By serwlet był poprawnie stworzony przez kontener serwletu, należy odpowiednio go zmapować:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/web-app_3_1.xsd"
         version="3.1">
    <servlet>
        <servlet-name>BaseServlet</servlet-name>
        <servlet-class>com.example.servlet.BaseServlet</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>BaseServlet</servlet-name>
        <url-pattern>/baseServlet</url-pattern>
    </servlet-mapping>
</web-app>
```

Implementacja serwletu Java polega na utworzeniu klasy dziedziczącej z klasy bibliotecznej
javax.servlet.http.HttpServlet i zaimplementowaniu w niej co najmniej jednej z następujących metod:

• public void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException,
IOException

• public void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException,
IOException
oraz opcjonalnie:

• public void init(ServletConfig config) throws ServletException

• public void destroy()

Metoda doGet() jest wywoływana w odpowiedzi na żądanie HTTP typu GET. Metoda doPost() jest
wywoływana w odpowiedzi na żądanie HTTP typu POST. Metoda init() jest wywoływana w chwili
ładowania serwletu do pamięci operacyjnej serwera aplikacji. Metoda destroy() jest wywoływana w chwili
usuwania serwletu z pamięci operacyjnej serwera aplikacji