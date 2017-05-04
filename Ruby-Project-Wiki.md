Welcome to the RubyProject wiki!
##############################################################################################

Technologies: Ruby on Rails, PostgreSQL.

Website is hosted on a Digital Ocean Virtual Private Server running Ubuntu 16.04.

Rails MVC setup:

Model: Script (rails_project/app/models):

    class Script < ActiveRecord::Base
        belongs_to :client
        validates_presence_of :input
        validates_presence_of :description, :message=>"Error Message"
    end

Model: Client (rails_project/app/models):
     
    class Client < ActiveRecord::Base
        has_many :scripts
    end

View:
Current Homepage Routed to
-(rails_project/app/views/script/list.html.erb):
    -checks for existing scripts
    - if none "No Scripts Found"
    - if existing it will print them in a list
    - gives option to create new script
    - (working on fixing this wiki entry)

  <pre><% if @scripts.blank? %>
            </p> No Scripts found. </p>
         <% else % ></pre>
            </p>Scripts:</p>
         </ul id = "scripts">
        <% @scripts.each do |c| %>
         </li><%= link_to c.input, {:action => 'show', :id => c.id} -%></li>
        <% end %>
         </ul>
       <% end %>
      </p><%= link_to "Add new Script", {:action => 'new' }%></p></pre>

Controllers: (rails_project/app/controllers):
    class ScriptsController < ApplicationController

        def list
           @scripts = Script.all
        end
    
        def show
           @script = Script.find(params[:id])
        end

        def new
           @script = Script.new
           @clients = Client.all
        end

        def script_params
           params.require(:scripts).permit(:input, :description, :subject_id, :created_at)
        end

        def index
            if params[:status] == "activated"
            @scripts = Script.activated
          else
             @scripts = Script.unactivated
          end
        end

    def create
       @script = Script.new(script_params)

       if @script.save
          redirect_to :action => 'list'
       else
          @clients = Client.all
          render :action => 'new'
       end
    end

    def edit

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

Client Table Creation: 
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

When running rake routes:
    
rails@RubyOnRails:~/rails_project$ rake routes

                 Prefix Verb   URI Pattern                    Controller#Action

           script_index GET    /script(.:format)              script#index

                        POST   /script(.:format)              script#create

             new_script GET    /script/new(.:format)          script#new

            edit_script GET    /script/:id/edit(.:format)     script#edit

                 script GET    /script/:id(.:format)          script#show

                        PATCH  /script/:id(.:format)          script#update

                        PUT    /script/:id(.:format)          script#update

                        DELETE /script/:id(.:format)          script#destroy

            script_list GET    /script/list(.:format)         script#list

             script_new GET    /script/new(.:format)          script#new

          script_create POST   /script/create(.:format)       script#create

          script_update PATCH  /script/update(.:format)       script#update

                        GET    /script/list(.:format)         script#list

            script_show GET    /script/show(.:format)         script#show

            script_edit GET    /script/edit(.:format)         script#edit

          script_delete GET    /script/delete(.:format)       script#delete

                        GET    /script/update(.:format)       script#update

    script_show_clients GET    /script/show_clients(.:format) script#show_clients

