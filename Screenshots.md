## Screenshots

Once CrissCross has been told where your SSRS server is, it can run your reports without any further configuration.

It uses jQuery UI to display report parameters, which means its more flexible and customisable than the default SSRS 'Report Manager'.
jQuery UI ThemeRoller can be used to set the colour scheme.

![](http://files.codeulike.com/static/crisscross/CrissCrossParams2_75.png)

For reports with lots of optional parameters, CrissCross lets the user choose which ones to display:

![](http://files.codeulike.com/static/crisscross/CrissCrossParamChooserExtract2_75.png)

![](http://files.codeulike.com/static/crisscross/CrissCrossDate2_75.png)

Selects and Multipicks are implemented with Eric Hynds' [jQuery UI MultiSelect Widget](https://github.com/ehynds/jquery-ui-multiselect-widget)

![](http://files.codeulike.com/static/crisscross/CrissCrossSelect2_75.png)

For Selects and Multipicks with lots of options, the UI MultiSelect Widget also allows filtering of options using a mini-search inside the drop-down:

![](http://files.codeulike.com/static/crisscross/CrissCrossMultiSearchExtract2.png)

CrissCross uses the standard ASP.NET ReportViewer for the report output, so all the export, paging and print features are the same as the default SSRS Report Manager:

![](http://files.codeulike.com/static/crisscross/CrissCrossReportViewer2_75.png)