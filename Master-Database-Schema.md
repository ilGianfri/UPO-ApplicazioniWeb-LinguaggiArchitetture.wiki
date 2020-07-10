<html>
  <body>
    <h1>Master Database Schema</h1>
    <div id="toc">
      <ul>
        <li class="table"><a href="#AspNetRoleClaims">AspNetRoleClaims</a></li>
        <li class="table"><a href="#AspNetRoles">AspNetRoles</a></li>
        <li class="table"><a href="#AspNetUserClaims">AspNetUserClaims</a></li>
        <li class="table"><a href="#AspNetUserLogins">AspNetUserLogins</a></li>
        <li class="table"><a href="#AspNetUserRoles">AspNetUserRoles</a></li>
        <li class="table"><a href="#AspNetUsers">AspNetUsers</a></li>
        <li class="table"><a href="#AspNetUserTokens">AspNetUserTokens</a></li>
        <li class="table"><a href="#GroupNodes">GroupNodes</a></li>
        <li class="table"><a href="#Groups">Groups</a></li>
        <li class="table"><a href="#JobReports">JobReports</a></li>
        <li class="table"><a href="#Jobs">Jobs</a></li>
        <li class="table"><a href="#Nodes">Nodes</a></li>
        <li class="table"><a href="#Schedules">Schedules</a></li>
      </ul>
    </div>
    <div class="table">
      <h2 id=""><a href="#toc" class="tocref">⇧</a>
        Database Properties
      </h2>
      <table>
        <thead>
          <tr>
            <th>Property</th>
            <th>Value</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td class="type">Database</td>
            <td class="type">\JobScheduler\master.db</td>
          </tr>
        </tbody>
      </table>
    </div>
    <div class="table">
      <h2 id="AspNetRoleClaims"><a href="#toc" class="tocref">⇧</a>Table AspNetRoleClaims</h2>
      <table>
        <thead>
          <tr>
            <th style="width:30ex">Name</th>
            <th style="width:20ex">Type</th>
            <th style="width:4ex">NULL</th>
            <th>Comment</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th><span class="pk" title="PRIMARY KEY sqlite_master_PK_AspNetRoleClaims">◆</span>Id</th>
            <td class="type">bigint</td>
            <td class="null">☐</td>
            <td><span class="flag">IDENTITY (1,1)</span></td>
          </tr>
          <tr>
            <th>RoleId</th>
            <td class="type">text</td>
            <td class="null">☐</td>
            <td><span class="flag" title="FK_AspNetRoleClaims_0_0">⇨ <a href="#AspNetRoles">AspNetRoles</a>.Id</span></td>
          </tr>
          <tr>
            <th>ClaimType</th>
            <td class="type">text</td>
            <td class="null">☒</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>ClaimValue</th>
            <td class="type">text</td>
            <td class="null">☒</td>
            <td>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
    <div class="table">
      <h2 id="AspNetRoles"><a href="#toc" class="tocref">⇧</a>Table AspNetRoles</h2>
      <table>
        <thead>
          <tr>
            <th style="width:30ex">Name</th>
            <th style="width:20ex">Type</th>
            <th style="width:4ex">NULL</th>
            <th>Comment</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th><span class="pk" title="PRIMARY KEY sqlite_autoindex_AspNetRoles_1">◆</span>Id</th>
            <td class="type">text</td>
            <td class="null">☐</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>Name</th>
            <td class="type">text</td>
            <td class="null">☒</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>NormalizedName</th>
            <td class="type">text</td>
            <td class="null">☒</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>ConcurrencyStamp</th>
            <td class="type">text</td>
            <td class="null">☒</td>
            <td>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
    <div class="table">
      <h2 id="AspNetUserClaims"><a href="#toc" class="tocref">⇧</a>Table AspNetUserClaims</h2>
      <table>
        <thead>
          <tr>
            <th style="width:30ex">Name</th>
            <th style="width:20ex">Type</th>
            <th style="width:4ex">NULL</th>
            <th>Comment</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th><span class="pk" title="PRIMARY KEY sqlite_master_PK_AspNetUserClaims">◆</span>Id</th>
            <td class="type">bigint</td>
            <td class="null">☐</td>
            <td><span class="flag">IDENTITY (1,1)</span></td>
          </tr>
          <tr>
            <th>UserId</th>
            <td class="type">text</td>
            <td class="null">☐</td>
            <td><span class="flag" title="FK_AspNetUserClaims_0_0">⇨ <a href="#AspNetUsers">AspNetUsers</a>.Id</span></td>
          </tr>
          <tr>
            <th>ClaimType</th>
            <td class="type">text</td>
            <td class="null">☒</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>ClaimValue</th>
            <td class="type">text</td>
            <td class="null">☒</td>
            <td>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
    <div class="table">
      <h2 id="AspNetUserLogins"><a href="#toc" class="tocref">⇧</a>Table AspNetUserLogins</h2>
      <table>
        <thead>
          <tr>
            <th style="width:30ex">Name</th>
            <th style="width:20ex">Type</th>
            <th style="width:4ex">NULL</th>
            <th>Comment</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th><span class="pk" title="PRIMARY KEY sqlite_autoindex_AspNetUserLogins_1">◆</span>LoginProvider</th>
            <td class="type">text</td>
            <td class="null">☐</td>
            <td>
            </td>
          </tr>
          <tr>
            <th><span class="pk" title="PRIMARY KEY sqlite_autoindex_AspNetUserLogins_1">◆</span>ProviderKey</th>
            <td class="type">text</td>
            <td class="null">☐</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>ProviderDisplayName</th>
            <td class="type">text</td>
            <td class="null">☒</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>UserId</th>
            <td class="type">text</td>
            <td class="null">☐</td>
            <td><span class="flag" title="FK_AspNetUserLogins_0_0">⇨ <a href="#AspNetUsers">AspNetUsers</a>.Id</span></td>
          </tr>
        </tbody>
      </table>
    </div>
    <div class="table">
      <h2 id="AspNetUserRoles"><a href="#toc" class="tocref">⇧</a>Table AspNetUserRoles</h2>
      <table>
        <thead>
          <tr>
            <th style="width:30ex">Name</th>
            <th style="width:20ex">Type</th>
            <th style="width:4ex">NULL</th>
            <th>Comment</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th><span class="pk" title="PRIMARY KEY sqlite_autoindex_AspNetUserRoles_1">◆</span>UserId</th>
            <td class="type">text</td>
            <td class="null">☐</td>
            <td><span class="flag" title="FK_AspNetUserRoles_0_0">⇨ <a href="#AspNetUsers">AspNetUsers</a>.Id</span></td>
          </tr>
          <tr>
            <th><span class="pk" title="PRIMARY KEY sqlite_autoindex_AspNetUserRoles_1">◆</span>RoleId</th>
            <td class="type">text</td>
            <td class="null">☐</td>
            <td><span class="flag" title="FK_AspNetUserRoles_1_0">⇨ <a href="#AspNetRoles">AspNetRoles</a>.Id</span></td>
          </tr>
        </tbody>
      </table>
    </div>
    <div class="table">
      <h2 id="AspNetUsers"><a href="#toc" class="tocref">⇧</a>Table AspNetUsers</h2>
      <table>
        <thead>
          <tr>
            <th style="width:30ex">Name</th>
            <th style="width:20ex">Type</th>
            <th style="width:4ex">NULL</th>
            <th>Comment</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th><span class="pk" title="PRIMARY KEY sqlite_autoindex_AspNetUsers_1">◆</span>Id</th>
            <td class="type">text</td>
            <td class="null">☐</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>UserName</th>
            <td class="type">text</td>
            <td class="null">☒</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>NormalizedUserName</th>
            <td class="type">text</td>
            <td class="null">☒</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>Email</th>
            <td class="type">text</td>
            <td class="null">☒</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>NormalizedEmail</th>
            <td class="type">text</td>
            <td class="null">☒</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>EmailConfirmed</th>
            <td class="type">bigint</td>
            <td class="null">☐</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>PasswordHash</th>
            <td class="type">text</td>
            <td class="null">☒</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>SecurityStamp</th>
            <td class="type">text</td>
            <td class="null">☒</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>ConcurrencyStamp</th>
            <td class="type">text</td>
            <td class="null">☒</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>PhoneNumber</th>
            <td class="type">text</td>
            <td class="null">☒</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>PhoneNumberConfirmed</th>
            <td class="type">bigint</td>
            <td class="null">☐</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>TwoFactorEnabled</th>
            <td class="type">bigint</td>
            <td class="null">☐</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>LockoutEnd</th>
            <td class="type">text</td>
            <td class="null">☒</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>LockoutEnabled</th>
            <td class="type">bigint</td>
            <td class="null">☐</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>AccessFailedCount</th>
            <td class="type">bigint</td>
            <td class="null">☐</td>
            <td>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
    <div class="table">
      <h2 id="AspNetUserTokens"><a href="#toc" class="tocref">⇧</a>Table AspNetUserTokens</h2>
      <table>
        <thead>
          <tr>
            <th style="width:30ex">Name</th>
            <th style="width:20ex">Type</th>
            <th style="width:4ex">NULL</th>
            <th>Comment</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th><span class="pk" title="PRIMARY KEY sqlite_autoindex_AspNetUserTokens_1">◆</span>UserId</th>
            <td class="type">text</td>
            <td class="null">☐</td>
            <td><span class="flag" title="FK_AspNetUserTokens_0_0">⇨ <a href="#AspNetUsers">AspNetUsers</a>.Id</span></td>
          </tr>
          <tr>
            <th><span class="pk" title="PRIMARY KEY sqlite_autoindex_AspNetUserTokens_1">◆</span>LoginProvider</th>
            <td class="type">text</td>
            <td class="null">☐</td>
            <td>
            </td>
          </tr>
          <tr>
            <th><span class="pk" title="PRIMARY KEY sqlite_autoindex_AspNetUserTokens_1">◆</span>Name</th>
            <td class="type">text</td>
            <td class="null">☐</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>Value</th>
            <td class="type">text</td>
            <td class="null">☒</td>
            <td>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
    <div class="table">
      <h2 id="GroupNodes"><a href="#toc" class="tocref">⇧</a>Table GroupNodes</h2>
      <table>
        <thead>
          <tr>
            <th style="width:30ex">Name</th>
            <th style="width:20ex">Type</th>
            <th style="width:4ex">NULL</th>
            <th>Comment</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th><span class="pk" title="PRIMARY KEY sqlite_autoindex_GroupNodes_1">◆</span>GroupId</th>
            <td class="type">bigint</td>
            <td class="null">☐</td>
            <td><span class="flag">IDENTITY (1,1)</span><span class="flag" title="FK_GroupNodes_1_0">⇨ <a href="#Groups">Groups</a>.Id</span></td>
          </tr>
          <tr>
            <th><span class="pk" title="PRIMARY KEY sqlite_autoindex_GroupNodes_1">◆</span>NodeId</th>
            <td class="type">bigint</td>
            <td class="null">☐</td>
            <td><span class="flag">IDENTITY (1,1)</span><span class="flag" title="FK_GroupNodes_0_0">⇨ <a href="#Nodes">Nodes</a>.Id</span></td>
          </tr>
        </tbody>
      </table>
    </div>
    <div class="table">
      <h2 id="Groups"><a href="#toc" class="tocref">⇧</a>Table Groups</h2>
      <table>
        <thead>
          <tr>
            <th style="width:30ex">Name</th>
            <th style="width:20ex">Type</th>
            <th style="width:4ex">NULL</th>
            <th>Comment</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th><span class="pk" title="PRIMARY KEY sqlite_master_PK_Groups">◆</span>Id</th>
            <td class="type">bigint</td>
            <td class="null">☐</td>
            <td><span class="flag">IDENTITY (1,1)</span></td>
          </tr>
          <tr>
            <th>Name</th>
            <td class="type">text</td>
            <td class="null">☒</td>
            <td>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
    <div class="table">
      <h2 id="JobReports"><a href="#toc" class="tocref">⇧</a>Table JobReports</h2>
      <table>
        <thead>
          <tr>
            <th style="width:30ex">Name</th>
            <th style="width:20ex">Type</th>
            <th style="width:4ex">NULL</th>
            <th>Comment</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th><span class="pk" title="PRIMARY KEY sqlite_master_PK_JobReports">◆</span>Id</th>
            <td class="type">bigint</td>
            <td class="null">☐</td>
            <td><span class="flag">IDENTITY (1,1)</span></td>
          </tr>
          <tr>
            <th>JobId</th>
            <td class="type">bigint</td>
            <td class="null">☒</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>ExitCode</th>
            <td class="type">bigint</td>
            <td class="null">☒</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>Pid</th>
            <td class="type">bigint</td>
            <td class="null">☒</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>Output</th>
            <td class="type">text</td>
            <td class="null">☒</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>StartTime</th>
            <td class="type">text</td>
            <td class="null">☐</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>ExitTime</th>
            <td class="type">text</td>
            <td class="null">☐</td>
            <td>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
    <div class="table">
      <h2 id="Jobs"><a href="#toc" class="tocref">⇧</a>Table Jobs</h2>
      <table>
        <thead>
          <tr>
            <th style="width:30ex">Name</th>
            <th style="width:20ex">Type</th>
            <th style="width:4ex">NULL</th>
            <th>Comment</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th><span class="pk" title="PRIMARY KEY sqlite_master_PK_Jobs">◆</span>Id</th>
            <td class="type">bigint</td>
            <td class="null">☐</td>
            <td><span class="flag">IDENTITY (1,1)</span></td>
          </tr>
          <tr>
            <th>Path</th>
            <td class="type">text</td>
            <td class="null">☒</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>Parameters</th>
            <td class="type">text</td>
            <td class="null">☒</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>Status</th>
            <td class="type">bigint</td>
            <td class="null">☐</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>GroupId</th>
            <td class="type">bigint</td>
            <td class="null">☒</td>
            <td><span class="flag" title="FK_Jobs_0_0">⇨ <a href="#Groups">Groups</a>.Id</span></td>
          </tr>
        </tbody>
      </table>
    </div>
    <div class="table">
      <h2 id="Nodes"><a href="#toc" class="tocref">⇧</a>Table Nodes</h2>
      <table>
        <thead>
          <tr>
            <th style="width:30ex">Name</th>
            <th style="width:20ex">Type</th>
            <th style="width:4ex">NULL</th>
            <th>Comment</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th><span class="pk" title="PRIMARY KEY sqlite_master_PK_Nodes">◆</span>Id</th>
            <td class="type">bigint</td>
            <td class="null">☐</td>
            <td><span class="flag">IDENTITY (1,1)</span></td>
          </tr>
          <tr>
            <th>Name</th>
            <td class="type">text</td>
            <td class="null">☒</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>IPStr</th>
            <td class="type">text</td>
            <td class="null">☒</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>Port</th>
            <td class="type">bigint</td>
            <td class="null">☐</td>
            <td>
            </td>
          </tr>
          <tr>
            <th>Role</th>
            <td class="type">bigint</td>
            <td class="null">☐</td>
            <td>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
    <div class="table">
      <h2 id="Schedules"><a href="#toc" class="tocref">⇧</a>Table Schedules</h2>
      <table>
        <thead>
          <tr>
            <th style="width:30ex">Name</th>
            <th style="width:20ex">Type</th>
            <th style="width:4ex">NULL</th>
            <th>Comment</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th><span class="pk" title="PRIMARY KEY sqlite_master_PK_Schedules">◆</span>Id</th>
            <td class="type">bigint</td>
            <td class="null">☐</td>
            <td><span class="flag">IDENTITY (1,1)</span></td>
          </tr>
          <tr>
            <th>JobId</th>
            <td class="type">bigint</td>
            <td class="null">☒</td>
            <td><span class="flag" title="FK_Schedules_0_0">⇨ <a href="#Jobs">Jobs</a>.Id</span></td>
          </tr>
          <tr>
            <th>Cron</th>
            <td class="type">text</td>
            <td class="null">☒</td>
            <td>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
    <div class="footer">
  </body>
</html>