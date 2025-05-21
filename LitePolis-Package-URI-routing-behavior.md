<html><body>
<!--StartFragment--><html><head></head><body><h1>LitePolis API URL Routing</h1>
<p>This guide explains how API URLs are structured and managed in LitePolis, ensuring that different router packages can coexist without conflicts.</p>
<h2>URL Structure Overview</h2>
<p>LitePolis follows a standardized URL structure that ensures unique endpoints across all router packages:</p>
<pre><code>/api/{router-prefix}/{endpoint-path}
</code></pre>
<p>Where:</p>
<ul>
<li><code>/api/</code> is the base path for all API endpoints</li>
<li><code>{router-prefix}</code> is specific to each router package</li>
<li><code>{endpoint-path}</code> is defined by the router package for its specific functionality</li>
</ul>
<h2>Router Package Isolation</h2>
<h3>How Routers Avoid Conflicts</h3>
<p>Each router package in LitePolis is isolated from others through several mechanisms:</p>
<ol>
<li><strong>Prefix-Based Routing</strong>: Every router package defines its own unique <code>prefix</code> that becomes part of the URL path</li>
<li><strong>FastAPI Sub-Router Architecture</strong>: Each router is a FastAPI Router object mounted at its own prefix</li>
</ol>
<h3>Example of Router Integration</h3>
<p>When examining the <code>core.py</code> code, we can see how routers are registered:</p>

```python
for import_name in routers:
    m = importlib.import_module(import_name)
    try:
        app.include_router(
            m.router,
            prefix=f'/api/{m.prefix}',
            dependencies=m.dependencies
        )
    except Exception as e:
        print(f"Error importing router {import_name}: {e}")
```

<p>This ensures that:</p>
<ul>
<li>Each router is mounted at its own unique prefix path</li>
<li>Router dependencies are preserved</li>
<li>Error handling prevents a failing router from affecting others</li>
</ul>
<h2>Router Package URL Examples</h2>
<p>Here are examples of how different router packages would have their endpoints mounted:</p>

Package Name | Import Name | Prefix | Full URL Path
-- | -- | -- | --
litepolis-router-auth | litepolis_router_auth | auth | /api/auth/login
litepolis-router-users | litepolis_router_users | users | /api/users/profile
litepolis-router-docs | litepolis_router_docs | docs | /api/docs/search
litepolis-router-payment | litepolis_router_payment | payment | /api/payment/checkout
litepolis-router-default | litepolis_router_default | v3 | /api/v3/status


<h2>Creating a Router Package with Custom Prefix</h2>
<p>When developing a new router package, you must define your prefix:</p>

```python
# In litepolis_router_example/__init__.py

from fastapi import APIRouter, Depends

# Create the router
router = APIRouter()

# Define the prefix for this router package
prefix = "example"  # This will mount at /api/example/...

# Define any FastAPI dependencies for all routes in this router if it is not included in the package
dependencies = []

# Add routes to your router
@router.get("/hello")  # Will be accessible at /api/example/hello
def hello_world():
    return {"message": "Hello from example router!"}
```

<h2>Reserved Prefixes</h2>
<p>To avoid conflicts, some prefixes are reserved by the LitePolis system:</p>
<ul>
<li><code>v1</code>, <code>v2</code>, <code>v3</code>, etc.: Reserved for core API versions</li>
<li><code>docs</code>: Reserved for API documentation (Swagger/ReDoc)</li>
<li><code>openapi.json</code>: Reserved for OpenAPI schema</li>
</ul>
<h2>UI Integration with API Routes</h2>
<p>UI packages have separate routing that doesn't interfere with API routes:</p>
<pre><code class="language-python">for import_name in user_interfaces:
    m = importlib.import_module(import_name)
    try:
        app.include_router(m.prefix, m.files, name=m.name)
    except Exception as e:
        print(f"Error importing UI {import_name}: {e}")
</code></pre>
<p>This allows UI components to coexist with API routes without path conflicts.</p>
<h2>Testing Your Router's URL Paths</h2>
<p>To verify your router's URL paths:</p>
<ol>
<li>
<p>Run LitePolis locally:</p>
<pre><code class="language-bash">litepolis deploy local
</code></pre>
</li>
<li>
<p>Visit the auto-generated documentation:</p>
<pre><code>http://localhost:8000/docs
</code></pre>
</li>
<li>
<p>All available endpoints will be displayed with their full paths.</p>
</li>
</ol>
<h2>Best Practices for URL Path Design</h2>
<ol>
<li><strong>Choose Descriptive Prefixes</strong>: Your prefix should clearly indicate the domain or functionality</li>
<li><strong>Use REST Conventions</strong>: Follow REST principles in your endpoint design
<ul>
<li>GET /api/users/ (list)</li>
<li>POST /api/users/ (create)</li>
<li>GET /api/users/{id} (retrieve)</li>
<li>PUT /api/users/{id} (update)</li>
<li>DELETE /api/users/{id} (delete)</li>
</ul>
</li>
<li><strong>Consistent Casing</strong>: Use kebab-case for URL paths (e.g., <code>/api/user-profiles/</code>)</li>
<li><strong>Versioning Strategy</strong>: Consider including versions in your router for future compatibility:
<pre><code class="language-python">prefix = "users/v1"  # Will mount at /api/users/v1/...
</code></pre></li>
</ol>
<h2>Troubleshooting URL Conflicts</h2>
<p>If you encounter URL conflicts:</p>
<ol>
<li><strong>Check for Duplicate Prefixes</strong>: Ensure no two router packages use the same prefix</li>
<li><strong>Inspect Deployed Routers</strong>: Use <code>litepolis deploy list-deps</code> to see all installed router packages</li>
<li><strong>Review FastAPI Logs</strong>: Error messages will indicate if a route couldn't be registered</li>
<li><strong>Check for Reserved Prefixes</strong>: Ensure you're not using a reserved prefix</li>
</ol>
</body>
</html>