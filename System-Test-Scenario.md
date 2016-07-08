(This test scenario assumes there is already some data in the database.  If not, you probably will have to add more than specified here.)

1. Log in and make sure you are in the Node App. (You will see Organization tab.)

1. Organization setup
  * Create a  new project or other group for your test data. Make it a context agent.  (Organization should be the first tab.)
  * Create a new coop worker agent, and a new user for that agent.  Remember the new user's userid and password.
  * Associate agents to your new project (Maintain Associations)
    * Associate you and the new agent to the new project as self employed workers.  
    * Associate a customer to your project. 
  * Make sure the Organization and All Agents pages are good.
  * Pop into the top links on both of those pages and make sure they look ok.

2. Resource setup
  * Create a new resource type (one that could be created in a process) (Inventory tab, Resource Types)
  * Change the resource type from the Resource Type page.
  * Make sure the Inventory, Resource Types pages look ok, filter ok.
  * Create a resource for the new resource type
  * Change the resource from the Resource page
  * Add a new location (Locations link on Inventory tab, then Create New Location link)

3. Supply
  * Create a new purchase exchange.  (Supply tab, pick type Purchase and Create Exchange)
    * Use your project as context; save left side; try each button on the right: new transfer, new commitment, work event, then edit and delete one of them.  On the transfer, create a new resource that can be consumed later as a component input to a process
  * Click into it from the report (Supply tab, Exchange List)
  * Try filtering the report

4. Demand
  * Create a customer order (Demand tab, Create Customer Order)
  * Create a work order and process (Demand tab, Plan Work) 
    * Take Self Employed Project pattern, choose something from each section, name the process
  * Change the work order (Demand tab, choose the work order)
    * Change process plan
    * Add a deliverable [needs more data setup?]
  * Click into Fulfill This Order for the customer order you created, take a look, take Go To Order
  * On the order page, add a process to produce the output
  * Go back and Delete the customer order (Demand tab), click through the warning
  * Click into Plan Work Using Recipe  [Recipes are not in use yet by FC but it should not give an error.]

5. Do some work as a node admin
  * Go to the All Work page, try the filters
  * Find your test process from the work order, add some notes  (All Work tab, Notes and Dates)
  * Click into Plan Work, go back
  * Click into Plan Work Using Recipe, go back
  * Click into Log Non-production Work
    * Add a time contribution, view report
  * Add a to-do (All Work tab, towards the bottom)
    * Assign to yourself
    * Change the to-do, then finish it (Change button, Done button)
    * Try the Unfinished To-do's and Finished To-do's links
  * Go to your test process (All Work tab, click on your process)
    * Add a requirement to one of the sections
    * Log a process planned output, put into inventory
    * Log an unplanned output
    * Commit to a task (I'll Work on This Later button)
    * Log a couple work contributions (I Did Some Work On This button)
    * If you can see Use, Consume, or Cite sections, try them out (hopefully you can see what you purchased)
    * Change something on the process (Change button)
    * Finish and then Unfinish the process (Finish button)
    * Try out one edit and one delete button on a commitment and on a logged event
  * Go to the Inventory page and look for the resource you created in the process (Inventory tab)
  * Click into the resource and look at the Event History and Incoming Value Flow
  * Go to the My Work page (My Work tab)
  * Try the links at the top and the Log Non-production Work button
  * Add a To-do (My Work tab, on the right)
    * Assign to yourself
    * Change the to-do, then finish it (Change button, Done button)
    * Add a to-do and delete it (Delete button)
  * Commit to a task (My Work tab, look for Take a Task buttons)
  * For a task you are already working on, take Work Now button, start timer, add description, stop timer after at least a minute, save and close
  * Unassign a task (My Work tab)
  * Close a task (My Work tab)
  * Log work on a process, just see if it goes to the process (My Work tab)

1. Log out.  Log in as the new coop worker user you created.  Make sure you are in the Coop Worker app.  (Non-process Logging should be the first tab.)

1. Go to the My Profile page 
  * Check all the skills, and Save
  * Click Change for Personal Information, make a change and save
  * Upload some picture

1. Go to the Map page
  * Add a location for your work
  * Change your location

1. Go to the Non-process Logging page (for non-project work like call center work)
  * Log some work and save

1. Go to the Process Logging page (for project work)
  * On the right, commit to a task using the Take This Task button
  * For a task you are already working on, take Work Now button, just make sure you get to the page.
  * Unassign a task (Process Logging tab)
  * Close a task (Process Logging tab)
  * Log work on the process created earlier (Process Logging tab)
    * Log some work (I Did Some Work On This button)

1. Log out, log back in as yourself (a node admin user).

1. Sell what you and your colleague made
  * Go to Demand page, go to Exchange Without Order (Freedom Coop Sale type)
  * Pick your project, enter a date and Save Changes
  * On the right side, log a New Commitment in the Delivery section
  * Create a transfer for your commitment, using the Transfer This button
    * For the Resource Transferred, pick the one you created
  * Create a transfer without a commitment in the Payment section
    * Make sure that Can Be Distributed In a Value Equation is checked
    * Enter a small test amount of FairCoin, but not too small as it will be divided up later
  * Log a work event (the work you did making the sale)
  * Go to Demand and Exchange List, click into the sale exchange you just made.
  * Make a small change to the left side and save it.

1. Create a Value Equation
  * Go to Distribution tab, click Create Value Equation, then Create New Value Equation
  * Name it, pick your project, take Straight Percentage, save
  * Take the Change button, make a minor change, and save
  * Add a bucket
    * Sequence 1, name, 10% to distribution agent Freedom Coop (will go directly to FC off the top)
    * Click Change, make a small change and save
  * Add another bucket
    * Sequence 2, name, 90%, filter method: Shipment or Delivery (no distribution agent), save
    * Add a Bucket Rule
      * Choose Time Contribution, One Distribution, change equation to quantity * 100 (or some number less than the sale price), save
      * Click Test Rule and make sure some data displays
  * Click Make This Live, you should see it on the value equation list page

1. Distribute some income
  * Click Value Equation Sandbox next to your new value equation (Distribution tab)
  * Enter an amount to distribute, select the delivery event you created in your sale
  * See if your results make sense (if it doesn't, it could be that all your test data does not inter-relate properly, check all of that first)
    * You should see Freedom Coop getting 10%, and you getting the rest for your work on your process that created the resource that was sold
  * If everything looks OK in the sandbox, you can continue on, click Distribute Income link.
     * Select your receipt from the customer to be distributed (from your sale)
     * Select your delivery to the customer in your bucket filter (from your sale)
  * Click Test Distribution Here First, and see if the results make sense (to make sure you chose right)
  * If so, click Distribute Income, and look at the distribution that was created
  * Check your email, you probably got a notification of a distribution
  * Check the FairCoin addresses to see if they have the right amounts (Distribution tab, Virtual Accounts link)
  * Take a look at the Distributions report, find and click into your distribution (Distribution tab, Distributions link)
