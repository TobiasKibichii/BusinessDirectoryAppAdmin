<h1>🧠 Business Directory Backend (Strapi)</h1>

<p>
This is the backend service for the Business Directory mobile application.
Built using <strong>Strapi (Headless CMS)</strong> with a <strong>MySQL database (XAMPP)</strong>
and integrated with <strong>ImageKit</strong> for cloud-based image management.
</p>



<h3>🚀 Tech Stack</h3>
<ul>
  <li>⚙️ <strong>Backend Framework:</strong> Strapi (Node.js Headless CMS)</li>
  <li>🗄️ <strong>Database:</strong> MySQL (XAMPP – Local Development)</li>
  <li>🖼️ <strong>Media Storage:</strong> ImageKit (Cloud Image Hosting)</li>
  <li>🔐 <strong>Authentication:</strong> Strapi JWT-based authentication</li>
  <li>🔗 <strong>API:</strong> Auto-generated RESTful APIs</li>
</ul>



<h3>🏗 Architecture Overview</h3>
<p>
Strapi manages content models and exposes REST APIs that are consumed by a React Native (Expo) mobile application.
</p>

<ol>
  <li>Content types are created in Strapi.</li>
  <li>Strapi automatically generates REST endpoints.</li>
  <li>MySQL stores relational data.</li>
  <li>ImageKit handles uploaded images.</li>
  <li>The mobile app fetches and displays data via HTTP requests.</li>
</ol>



<h3>📂 Content Collections</h3>

<h4>1️⃣ Sliders</h4>
<ul>
  <li>Stores promotional or featured images</li>
  <li>Displayed as sliding banners on the mobile app homepage</li>
  <li>Images hosted via ImageKit</li>
</ul>

<h4>2️⃣ Categories</h4>
<ul>
  <li>Business classifications (e.g., Restaurants, Hotels, Services)</li>
  <li>One category can have many businesses</li>
</ul>
<p><strong>Relationship:</strong> One-to-Many → Category → Businesses</p>

<h4>3️⃣ Businesses List</h4>
<ul>
  <li>Business name</li>
  <li>Description</li>
  <li>Location</li>
  <li>Contact information</li>
  <li>Images (hosted via ImageKit)</li>
  <li>Related Category</li>
</ul>
<p><strong>Relationship:</strong> Many-to-One → Each Business belongs to one Category</p>

<h4>4️⃣ User Lists</h4>
<ul>
  <li>Custom lists created by users</li>
  <li>Can contain multiple businesses</li>
  <li>Allows users to organize saved places</li>
</ul>

<h4>5️⃣ User Favorites</h4>
<ul>
  <li>Stores businesses marked as favorite by users</li>
  <li>Connects users with businesses</li>
</ul>



<h3>🔗 Relationships Overview</h3>
<ul>
  <li>Category → Businesses (One-to-Many)</li>
  <li>Business → Category (Many-to-One)</li>
  <li>Users → Favorites</li>
  <li>Users → Custom Lists</li>
  <li>Lists → Businesses</li>
</ul>

<p>
Strapi automatically handled relational mapping and foreign key management in MySQL.
</p>



<h3>🖼 Image Handling (ImageKit Integration)</h3>
<ul>
  <li>Stores images in the cloud</li>
  <li>Optimizes and delivers images via CDN</li>
  <li>Reduces server storage load</li>
  <li>Improves performance for the mobile app</li>
</ul>

<p>
Images uploaded via Strapi are stored and served from ImageKit URLs.
</p>



<h3>🔐 Authentication & Permissions</h3>
<ul>
  <li>JWT-based authentication</li>
  <li>Role-based access control (RBAC)</li>
  <li>Public and authenticated routes configured via Strapi permissions</li>
</ul>



<h3>🛠 Local Development Setup</h3>

<h4>1️⃣ Install Dependencies</h4>
<pre><code>npm install</code></pre>

<h4>2️⃣ Configure Environment Variables</h4>
<p>Create a <code>.env</code> file:</p>

<pre><code>
DATABASE_CLIENT=mysql
DATABASE_HOST=127.0.0.1
DATABASE_PORT=3306
DATABASE_NAME=your_db_name
DATABASE_USERNAME=your_username
DATABASE_PASSWORD=your_password

IMAGEKIT_PUBLIC_KEY=your_public_key
IMAGEKIT_PRIVATE_KEY=your_private_key
IMAGEKIT_URL_ENDPOINT=your_url_endpoint
</code></pre>

<h4>3️⃣ Start Development Server</h4>
<pre><code>npm run develop</code></pre>

<p><strong>Strapi Admin Panel:</strong><br/>
http://localhost:1337/admin
</p>



<h3>📱 Connected Frontend</h3>
<p>
This backend serves a React Native (Expo) mobile application which consumes the generated REST APIs.
</p>



<h3>🎯 Key Features</h3>
<ul>
  <li>Structured relational data modeling</li>
  <li>Cloud-based image storage (ImageKit)</li>
  <li>Auto-generated REST APIs</li>
  <li>Role-based permissions</li>
  <li>Scalable content management system</li>
</ul>
