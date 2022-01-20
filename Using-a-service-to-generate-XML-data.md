A common usecase of the widget is to generate custom visualizations.
You can generate the XML file from a service dynamically, and the widget will display it. 
An example of generating the workflow is available [here](http://roicentersvn/placatus/ShellWorkshop_Entities/src/branch/master/Things/ShellWorkflowMashupServices.xml#L509-L575).

Another such example is a resource allocation mashup, showing project allocated to resources over a timespan ![Resource allocation](https://i.imgur.com/tocNYoH.png).

You can download the related entities from [here](https://ptccloud-my.sharepoint.com/:u:/g/personal/placatus_ptc_com/EYgPFSOaHotOvpvQIuGbJFMB7RaYgDjIB5rDTnBymF8P6g?e=84M8B5).

The generation service looks like this: 
```javascript
function map(x, in_min, in_max, out_min, out_max)
{
    return (x - in_min) * (out_max - out_min) / (in_max - in_min) + out_min;
}
function daysInMonth(month, year) {
    return new Date(year, month, 0).getDate();
}

// Returns the ISO week of the date.
Date.prototype.getWeek = function () {
    var date = new Date(this.getTime());
    date.setHours(0, 0, 0, 0);
    // Thursday in current week decides the year.
    date.setDate(date.getDate() + 3 - (date.getDay() + 6) % 7);
    // January 4 is always in week 1.
    var week1 = new Date(date.getFullYear(), 0, 4);
    // Adjust to Thursday in week 1 and count number of weeks from date to week1.
    return 1 + Math.round(((date.getTime() - week1.getTime()) / 86400000
        - 3 + (week1.getDay() + 6) % 7) / 7);
}

function getMonday(d) {
    d = new Date(d);
    var day = d.getDay(),
        diff = d.getDate() - day + (day == 0 ? -6 : 1); // adjust when day is sunday
    return new Date(d.setDate(diff));
}

const monthNamesLong = ['January', 'February', 'March', 'April', 'May', 'June', 'July', 'August', 'September', 'October', 'November', 'December'];
const monthNamesShort = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'June', 'July', 'Aug', 'Sept', 'Oct', 'Nov', 'Dec'];

// the initial model (empty)
var mxGraphModel = <mxGraphModel dx="750" dy="750" grid="1" gridSize="10" guides="1" tooltips="1" connect="0" arrows="0" fold="0" page="1" pageScale="1" pageWidth="6000" pageHeight="850" background="#ffffff" math="0" shadow="0">
                        <root>
                            <mxCell id="0" />
                            <mxCell id="1" parent="0"/>
                        </root>
                    </mxGraphModel>;

const CELL_HEIGHT = 20;

// find the minimum and maximum date in the allocation data
//  the min date is one of the start dates
var minDate = allocationData.rows[0].StartDate;
// the max date is one of the end dates
var maxDate = allocationData.rows[0].EndDate;
for (var i = 1; i < allocationData.rows.length; i++) {
    var row = allocationData.rows[i];
    if(row.EndDate.getTime() > maxDate.getTime()) {
        maxDate = row.EndDate;
    }
    if(row.StartDate.getTime() < minDate.getTime()) {
        minDate = row.StartDate;
    }
}

allocationData.Sort({
    ascending: true,
    name: "WorkBench"
});

var previousWB = allocationData.rows[0].WorkBench;
var runningY = 5;
// now iterate through the allocations and begin drawing the stuff
for (var i = 0; i < allocationData.rows.length; i++) {
    var row = allocationData.rows[i];
    if(i == 0 || previousWB != row.WorkBench) {
        if (i != 0) {
            runningY += CELL_HEIGHT + 10;
        }
        mxGraphModel.root.mxCell += <mxCell parent="1" id={row.WorkBench + "Container"} value="" style="whiteSpace=wrap;html=1;strokeColor=#000000;strokeWidth=0.1;fillColor=#ffffff;fontSize=14;" vertex="1">
                                        <mxGeometry x="0" y={runningY - 5} width="805" height={CELL_HEIGHT + 5} as="geometry"/>
                                    </mxCell>;
        mxGraphModel.root.mxCell += <mxCell parent={row.WorkBench + "Container"} id={row.WorkBench + "Title"}  value={row.WorkBench} style="text;html=1;strokeColor=none;fillColor=none;align=left;verticalAlign=middle;whiteSpace=wrap;fontSize=6;fontStyle=1;" vertex="1">
                                        <mxGeometry x="1" y={CELL_HEIGHT / 2 } width="20" height="5" as="geometry"/>
                                    </mxCell>;  
        previousWB = row.WorkBench;
    }
    var cellPosition = {
        // map the start time to 0->100
        x: map(row.StartDate.getTime(), minDate.getTime(), maxDate.getTime(), 0, 750),
        y: 2.5
    };
    // get the width
    cellPosition.width = map(row.EndDate.getTime(), minDate.getTime(), maxDate.getTime(), 0, 750) - cellPosition.x;
    var duration = row.EndDate.getTime() - row.StartDate.getTime();
    var weekCount = Math.round(duration / (7 * 1000 * 60 * 60 * 24));
    var daysCount = Math.round(duration % (7 * 1000 * 60 * 60 * 24) / (60 * 60 * 24 * 1000));
    var cellTooltip = "Duration: " + weekCount + " weeks" + (daysCount > 0 ? " and " + daysCount  + " days" : "");
    mxGraphModel.root.mxCell += <mxCell parent={row.WorkBench + "Container"} id={ row.Name + row.WorkBench} value={ JSON.stringify({ name: "PSP " + row.Name, tooltip: cellTooltip}) } style ={ "text;html=1;whiteSpace=wrap;verticalAlign=middle;startSize=26;fillColor=#ffa400;align=center;rounded=1;strokeColor=#36393d;strokeWidth=0.1;fontSize=6;fontColor=#4D4D4D;opacity=60;" } vertex = "1" >
                                    <mxGeometry x={ 50 + cellPosition.x } y={ cellPosition.y } width={ cellPosition.width } height={ CELL_HEIGHT } as="geometry" />
                                </mxCell>;
}

// now create the date footer
mxGraphModel.root.mxCell += <mxCell id="monthNames" value="" style="rounded=0;whiteSpace=wrap;html=1;strokeColor=none;fillColor=none;fontSize=9;fontColor=#4D4D4D;opacity=60;align=left;" parent="1" vertex="1">
                                <mxGeometry x="50" y={runningY + CELL_HEIGHT } width="750" height={CELL_HEIGHT} as="geometry"/>
                            </mxCell>


var runningX = 0;
var date = minDate;
while (date < maxDate) {
    var stringDate = monthNamesShort[date.getMonth()] + " " + date.getFullYear().toString().substring(2);
    var endMonthDate = new Date(date.getFullYear(), date.getMonth() + 1, 1);
    if(maxDate.getFullYear() == date.getFullYear() && maxDate.getMonth() == date.getMonth()) {
        endMonthDate = maxDate;
    }
    var dateWidth = map(endMonthDate.getTime(), minDate.getTime(), maxDate.getTime(), 0, 750) - map(date.getTime(), minDate.getTime(), maxDate.getTime(),0, 750);
    
    mxGraphModel.root.mxCell += <mxCell id={ stringDate } value = { stringDate } style="rounded=0;whiteSpace=wrap;html=1;strokeWidth=0.5;strokeColor=black;fillColor=#e1d5e7;fontSize=6;fontColor=#4D4D4D;opacity=60;align=center;" parent="monthNames" vertex="1">
                                    <mxGeometry x={runningX} y="1" width={dateWidth} height="10" as="geometry"/>
                                </mxCell>
    runningX += dateWidth;
    date = endMonthDate;
}


runningY += 10;
// now create the weekNumber footer
mxGraphModel.root.mxCell += <mxCell id="weekNumbers" value="" style="rounded=0;whiteSpace=wrap;html=1;strokeColor=none;fillColor=none;fontSize=9;fontColor=#4D4D4D;opacity=60;align=left;" parent="1" vertex="1">
                                <mxGeometry x="50" y={runningY + CELL_HEIGHT } width="750" height={CELL_HEIGHT} as="geometry"/>
                            </mxCell>
var runningX = 0;
var date = minDate;
while (date < maxDate) {
    var stringDate = date.getWeek();
    var endMonthDate = new Date(getMonday(date).getTime() + 1000 * 60 * 60 * 24 * 7);
    if(maxDate.getFullYear() == date.getFullYear() && maxDate.getMonth() == date.getMonth() && maxDate.getWeek() == stringDate) {
        endMonthDate = maxDate;
    }
    var dateWidth = map(endMonthDate.getTime(), minDate.getTime(), maxDate.getTime(), 0, 750) - map(date.getTime(), minDate.getTime(), maxDate.getTime(),0, 750);
    
    mxGraphModel.root.mxCell += <mxCell id={ stringDate + date.getFullYear() } value = { stringDate } style="rounded=0;whiteSpace=wrap;html=1;strokeWidth=0.5;strokeColor=black;fillColor=#e1d5e7;fontSize=6;fontColor=#4D4D4D;opacity=60;align=center;" parent="weekNumbers" vertex="1">
                                    <mxGeometry x={runningX} y="1" width={dateWidth} height="10" as="geometry"/>
                                </mxCell>
    runningX += dateWidth;
    date = endMonthDate;
}


var result = mxGraphModel;
```