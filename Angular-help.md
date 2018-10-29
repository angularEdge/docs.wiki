# Create Component 
   ng generate component employee-details
   ##     what wiil happen when you run above command
By default it will add these files to the project
   1. employee-details.css   : CSS file for this component 
   2. employee-details.html  : Template file for this component
   3. employee-details.ts    : Code /TypeScript file for this component
   4. employee-details.spec.ts : Karma Test file for this component


Also add the dependencty to the required files ... i.e. app.module.ts

import { EmployeeDetailsDirective } from './employee-details.component';

@NgModule({
  declarations: [
    AppComponent,
   EmployeeDetailsComonent,
    ],

# # Create Service 
   ng generate service employee-details



More to come

#    appShell
#    application
#    class
#    component
#    directive
#    enum
#    guard
#    interface
#    library
#    module
#    pipe
#    service
#    serviceWorker
#    universal