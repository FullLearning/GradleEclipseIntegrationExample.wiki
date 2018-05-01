```
import java.io.IOException;
import java.io.PrintWriter;

import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;


public class HelloAppEngine extends HttpServlet {

        @Override
        public void doGet(HttpServletRequest req, HttpServletResponse res) throws IOException {
                
                System.out.println("Hello world");
                PrintWriter writer = res.getWriter();
        
                writer.println("Hello world!");
        }
}
```