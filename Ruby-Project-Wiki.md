Welcome to the RubyProject wiki!
##############################################################################################

Technologies: Ruby on Rails, PostgreSQL.

Website is hosted on a Digital Ocean Virtual Private Server running Ubuntu 16.04.

Databases: library_development, library_production, library_test

Tables: scripts, clients

Script Creation: 
-(project/db/migrate/20170418201414_scripts.rb)
- Creates a table to hold user inputted scripts
- Holds the script (text) a description, a subject_id, and a timestamp of creation.
- Checks for null input value
- Can create and erase itself

      class Scripts < ActiveRecord::Migration[5.0]

       def self.up
            create_table :scripts do |t|
                    t.column :input, :string, :limit => 100, :null =>false
                    t.column :description, :text
                    t.column :subject_id, :integer
                    t.column :created_at, :timestamp
            end
       end

        def self.down
                drop_table :scripts
        end
      end

Client Creation: 
- (project/db/migrate/20170418201427_clients.rb)
- Holds different clients
- Root client will be unaffected and can restore the table of user(s)
- Has a name
- Can create and erase itself

        class Clients < ActiveRecord::Migration[5.0]
          def self.up

             create_table :clients do |t|
                    t.column :name, :string
            end

            Client.create :name => "Root"
            Client.create :name => "User1"
            Client.create :name => "User2"

       end

       def self.down
            drop_table :clients
       end
    end

Database yml:
-Basic setup of postgreSQL databases.

    default: &default
     adapter: postgresql
     encoding: unicode

   development:
     adapter: postgresql
     encoding: unicode
     database: library_development
     username: rails
     password: <% ENV['APP_DATABASE_PASSWORD'] %>

   production:
     adapter: postgresql
     encoding: unicode
     database: library_production
     username: rails
     password: <% ENV['APP_DATABASE_PASSWORD'] %>

   test:
     adapter: postgresql
     encoding: unicode
     database: library_test
     username: rails
     password: <% ENV['APP_DATABASE_PASSWORD'] %>


Current Homepage Routed to
-list.html.erb
-checks for existing scripts
- if none "No Scripts Found"
- if existing it will print them in a list
- gives option to create new script
- (working on fixing this wiki entry)
    <pre><% if @scripts.blank? %></pre>
         <pre> <p> No Scripts found. </p></pre>
        <pre><% else % ></pre>
         <pre> <p>Scripts:</p></pre>
   <pre> <ul id = "scripts"></pre>
      <pre>  <% @scripts.each do |c| %></pre>
      <pre>      <li><%= link_to c.input, {:action => 'show', :id => c.id} -%></li></pre>
     <pre>   <% end %></pre>
    <pre></ul></pre>
   <pre> <% end %></pre>
   <pre> <p><%= link_to "Add new Script", {:action => 'new' }%></p></pre>

Route: 

    Rails.application.routes.draw do
        get 'script/list'
        get 'script/new'
        post 'script/create'
        patch 'script/update'
        get 'script/list'
        get 'script/show'
        get 'script/edit'
        get 'script/delete'
        get 'script/update'
        get 'script/show_clients'
    end