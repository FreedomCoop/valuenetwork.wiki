(This test scenario assumes there is already some data in the database.  If not, you probably will have to add more than specified here.)

1. Organization setup
  * Create a  new project or other group for your test data. Make it a context agent.  (Organization tab)
  * Create a new agent, and a new user for that agent.
  * Associate you and the new agent to the new project.  (Maintain Associations) 
  * Make sure the Organization and All Agents pages are good.
  * Pop into all the links on both of those pages and make sure they look ok.

2. Resource setup
  * Create a new resource type (one that could be created in a process). (Inventory tab, Resource Types)
  * Change the resource type from the Resource Type page.
  * Make sure the Inventory, Resource Types pages look ok, filter ok.
  * Create a resource for the new resource type.
  * Change the resource from the Resource page.
  * Add a new location. (Locations link on Inventory tab, then Create New Location link)

3. Supply
  * Create a new purchase exchange.  (Supply tab, pick type Purchase and Create Exchange)
    * Use your project as context; save left side; try each button on the right: new transfer, new commitment, work event, then edit and delete one of them.  On the transfer, create a new resource that can be consumed later as a component input to a process.
  * Click into it from the report. (Supply tab, Exchange List)
  * Try filtering the report.

4. Demand
  * Create a customer order (Demand tab, Create Customer Order)
  * Create a work order and process (Demand tab, Plan Work)  [Recipes are not in use yet.]
    * Take Self Employed Project pattern, choose some resource types, name the process
  * Change the work order (Demand tab, choose the work order)
    * Change process plan
    * Add a deliverable
  