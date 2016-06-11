Name
       results_system.pl

Description
       The script is part of the Results System and is designed to be called from a browser. It is most 
       commonly be called using GET parameters.

       Examples:

       /cgi-bin/results_system/dev/common/results_system.pl?page=frame&system=sehca

       /cgi-bin/results_system/dev/common/results_system.pl?system=sehca&page=results_index

       /cgi-bin/results_system/dev/common/results_system.pl?system=sehca&page=tables_index

       ·    system

            The results system which is to be called. The system can support several independent systems 
            within the same directory structure and using the same code base. eg HCL for Hampshire
            Cricket League and SEHCA for South East Hampshire Cricket Association.

            This parameter is mandatory.

       ·    page

            The HTML page which the script should output. This parameter is mandatory.

            ·    results_index

            ·    tables_index

            ·    frame

            ·    menu

            ·    week_fixtures

            ·    week_results

            ·    save_results

            ·    blank

Functions
   output_frame
       Write the HTML for a frame based on common/results.htm in the htdocs directory to the standard output.

       It changes the paths and the system information, but nothing else.

   output_page
       Write the HTML for the page to the standard output.

