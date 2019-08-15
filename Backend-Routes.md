## API Endpoints
<dl>
  <dt><code>users</code></dt>
  <dd>
    <code>POST /api/users/current</code> - bearer token<br />
    <code>POST /api/users/login</code> - log in<br />
    <code>POST /api/users/register</code> - sign up
  </dd>
  <dt><code>tasks</code></dt>
  <dd>
    <code>GET /api/tasks</code> - authorized user's tasks<br />
    <code>POST /api/tasks</code> - create new task<br />
    <code>PATCH /api/tasks/:id</code> - update task<br />
    <code>DELETE /api/tasks/:id</code> - delete task
  </dd>
</dl>
