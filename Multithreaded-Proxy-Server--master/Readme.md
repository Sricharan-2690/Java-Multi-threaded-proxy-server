# Multithreaded Proxy Server with Caching

## Contents

1. Introduction
2. System Requirements
3. Proxy Configuration
4. Running the Application
5. References

---

## 1. Introduction

This project implements a **multithreaded proxy server with caching**.

The client sends requests to the proxy server, which first checks its local cache:

- If the requested page or file is available in the cache, the proxy server immediately returns the cached response to the client.
- If the requested resource is not available in the cache, the proxy server forwards the request to the destination web server.
- The proxy server receives the response from the web server, sends it back to the client, and stores it in the cache for future requests.

The server operates in a **multithreaded environment**, where each client request is handled by a separate thread, enabling concurrent processing of multiple requests.

> **Note:** The proxy server currently supports **HTTP GET requests only**.

---

## 2. System Requirements

### Software Requirements

- Java Development Kit (JDK) or Java Runtime Environment (JRE)
- Eclipse IDE (Developed and tested using Eclipse Mars)

---

## 3. Proxy Configuration

To route browser traffic through the proxy server:

### Mozilla Firefox Configuration

1. Open Firefox and click the **Menu** button.
2. Select **Options**.
3. Navigate to **Advanced** settings.
4. Open the **Network** tab.
5. Click **Clear Now** to clear cached web content.
6. Click **Settings** under the Connection section.
7. Select **Manual proxy configuration**.
8. Enter the following values:

```text
HTTP Proxy: 127.0.0.1
Port: 8080
```

9. Save the configuration.

---

## 4. Running the Application

1. Import the project into Eclipse.
2. Right-click the project and select:

   ```text
   Run As → Java Application
   ```

3. Open a browser and visit URLs such as:

   ```text
   http://www.yahoo.com/
   http://www.firefox.com/
   https://facebook.com/
   ```

4. After browsing, right-click the project and select **Refresh**.
5. A file named `logRequests.txt` will appear in the project.
6. Open the file to view request logs.

### Logged Information

Each request entry contains:

- Date and Time
- Host Name
- Client IP Address
- Request Length
- Response Length
- Time Elapsed
- Host IP Address
- Host Port Number

### Console Messages

- If a resource is **not available in the cache**, a cache miss message is displayed.
- If a resource **exists in the cache**, the console displays:

  ```text
  Available in cache
  ```

---

## 5. References

1. http://tutorials.jenkov.com/java-multithreaded-servers/multithreaded-server.html
2. http://www.tutorialspoint.com/javaexamples/net_multisoc.htm
3. http://www.java2s.com/Tutorial/Java/0320__Network/AmultithreadedSocketServer.htm
4. https://abet.soe.ucsc.edu/sites/default/files/ce155-middle.pdf
5. http://www.christianschenk.org/blog/implementing-a-simple-cache-with-java/

---
