# InfluxDB endpoints:
## writeVoltagebyId: (Post)
Inputs:
* bus: BusID of the point being written
* voltage: Float value of the voltage
## getVoltageById: (Get)
Inputs:
* busId: busID of the node you want to receive values from.

Outputs:
* All fields associated with the most recent point of the given busId
## comparison: (Get)
Inputs:
* start?: Query will return all points after the start time. Defaults to 30 days ago
* stop?: Query will return all points before the stop time. Defaults to now
* busId?: busID of the node you want to receive values from.
* curr_flg?: If parameter is present the query will only return the most recent values
* power_type?: Name of the field to be returned. Defaults to activePower
* comparison_type: 1 if greater than. 2 if less than. Anything else is equal to.
* comp_val: Value to compare to

Outputs:
* All points in the database that meet the specified parameters.
## generic: (Get)
Inputs:
* start?: Query will return all points after the start time. Defaults to 30 days ago
* stop?: Query will return all points before the stop time. Defaults to now
* busId?: busID of the node you want to receive values from.
* power_type?: Name of the field to be returned. Defaults to activePower
* lowest_value?: All returned rows will have value greater than this param
* highest_value?: All returned rows will have value less than this param
* extrema_type?: MAX if top values. MIN if bottom.
* count?: number of rows to be returned. Defaults to 20.

Outputs:
* All points which meet the specified parameters.
## getAllCurrentVoltageFrontend: (Get)
Outputs:
*  The most recent active and reactive power for all buses.
## uploadCsv: (Post)
Inputs:
* url: Url which links to the csv to be uploaded. Csv must have headers: “_time”& “_measurement” as well as any other fields to be uploaded.
## uploadTestCsv: (Post)
* Uploads csv to the database changing the time of all points to be today’s date.
## getExtreme: (Get)
Inputs: 
* start?: Query will return all points after the start time. Defaults to 30 days ago
* stop?: Query will return all points before the stop time. Defaults to now
* power_type?: Name of the field to be returned. Defaults to activePower
* extrema_type: MAX if top values. MIN if bottom. 
* count: number of rows to be returned.

Outputs:
* The top/bottom {count} values in the given time range.
