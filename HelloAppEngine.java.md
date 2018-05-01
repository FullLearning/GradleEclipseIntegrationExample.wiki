```
import java.io.IOException;
import java.io.PrintWriter;

import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;


public class HelloAppEngine extends HttpServlet {
        
        static Logger log = Logger.getLogger(HelloAppEngine.class);

        @Override
        public void doGet(HttpServletRequest req, HttpServletResponse res) throws IOException {
                
                log.info("Hello James hello world");
                PrintWriter writer = res.getWriter();
        
                writer.println("Hello world James Mortensen!");
        }
}
```