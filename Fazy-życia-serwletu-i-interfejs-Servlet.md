# Fazy życia serwletu
Cykl życia serwletów jest związany z trzema metodami. Są to: 
- init() - metoda, w której serwlet jest inicjializowany i tworzona jest instancja obiektu klasy HttpServlet lub innej implementującej interfejs Servlet 
- service() - metoda, w której obsługiwane są żądania serwletu. 
- destroy() -  metoda, w której serwlet staje się niedostępny dla kilenta Http oraz klasa serwletu jest przekazywana do garbage collectora

Metody te są zaimplementowane niemal we wszystkich serwletach i wywoływane przez serwer w określonych sytuacjach. Każdy serwlet musi implementować interfejs o nazwie **Servlet**, którego zadaniem jest zarządzanie cyklem życia serwletu.

# Interfejs Servlet:
```java
public interface Servlet {
    void init(ServletConfig var1) throws ServletException;

    ServletConfig getServletConfig();

    void service(ServletRequest var1, ServletResponse var2) throws ServletException, IOException;

    String getServletInfo();

    void destroy();
}
```
Zazwyczaj nie implementuje się bezpośrednio interfejsu Servlet. Zamiast tego wykorzystuje się klasy abstrakcyjne ze zaimplementowanym interfejsem. Jedną z takich klas jest właśnie **GenericServlet**
```java
public abstract class GenericServlet implements Servlet, ServletConfig, Serializable {
    private static final long serialVersionUID = 1L;
    private transient ServletConfig config;

    public GenericServlet() {
    }

    public void destroy() {
    }

    public String getInitParameter(String name) {
        return this.getServletConfig().getInitParameter(name);
    }

    public Enumeration<String> getInitParameterNames() {
        return this.getServletConfig().getInitParameterNames();
    }

    public ServletConfig getServletConfig() {
        return this.config;
    }

    public ServletContext getServletContext() {
        return this.getServletConfig().getServletContext();
    }

    public String getServletInfo() {
        return "";
    }

    public void init(ServletConfig config) throws ServletException {
        this.config = config;
        this.init();
    }

    public void init() throws ServletException {
    }

    public void log(String msg) {
        this.getServletContext().log(this.getServletName() + ": " + msg);
    }

    public void log(String message, Throwable t) {
        this.getServletContext().log(this.getServletName() + ": " + message, t);
    }

    public abstract void service(ServletRequest var1, ServletResponse var2) throws ServletException, IOException;

    public String getServletName() {
        return this.config.getServletName();
    }
}
```

