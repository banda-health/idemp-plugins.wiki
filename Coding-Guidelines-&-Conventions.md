## General
<table>
	<thead>
		<tr>
			<th align="left" valign="top">Convention / Code Practice</th>
			<th align="left" valign="top">Guideline</th>
			<th align="left" valign="top">Guiding Principle</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td valign="top">Avoid * imports</td>
			<td valign="top">Just don't do it.</td>
			<td valign="top">Avoid practices that will cause code to break easier if dependencies change.</td>
		</tr>
		<tr>
			<td valign="top">Variable/method naming</td>
			<td valign="top">Do not use abbreviations, and be descriptive.</td>
			<td valign="top">Write readable code.</td>
		</tr>
	</tbody>
</table>

## idemp-rest
<table>
	<thead>
		<tr>
			<th align="left" valign="top">Convention / Code Practice</th>
			<th align="left" valign="top">Guideline</th>
			<th align="left" valign="top">Guiding Principle</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td valign="top">Model Constructors</td>
			<td valign="top">Each model should have two and only two constructors:<ol><li>An empty constructor (especially needed for Jackson deserialization)</li><li>A constructor with a single parameter of the iDempiere model this model matches</li></ol></td>
			<td valign="top">Keep it simple</td>
		</tr>
	</tbody>
</table>

<h2>Service Method Naming</h2>
<p>Most of our services will have the following methods with the following functions performed for their specific entity. Some services may have additional methods for specific behavior that they need, while others may not require/need all the methods, so may not define them.</p>
<table>
	<thead>
		<tr>
			<th align="left" valign="top">Method Name</th>
			<th align="left" valign="top">Behavior</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td valign="top">Get</td>
			<td valign="top">Will get entities based on prescribed pagination and sorting (typically defined as method parameters).</td>
		</tr>
		<tr>
			<td valign="top">GetByUuid</td>
			<td valign="top">Gets an individual entity based on it's unique identifier.</td>
		</tr>
		<tr>
			<td valign="top">Save</td>
			<td valign="top">Saves an entity to the DB and returns it</td>
		</tr>
		<tr>
			<td valign="top">Process</td>
			<td valign="top">Processing an entity (typically only used for transaction entities, such as Orders, Invoices, and Payments).</td>
		</tr>
		<tr>
			<td valign="top">SaveAndProcess</td>
			<td valign="top">A sugar method that combines the "Save" and "Process" methods above.</td>
		</tr>
		<tr>
			<td valign="top">Delete</td>
			<td valign="top">A method that deletes an entity from the DB and returns a boolean as to whether it was successful or not.</td>
		</tr>
	</tbody>
</table>
<h2>REST Endpoint Structure</h2>
<p>Our rest endpoints will have the following structure. They will be plural and a noun pertaining to the entities they fetch.</p>
<table>
	<thead>
		<tr>
			<th align="left" valign="top">Endpoint</th>
			<th align="left" valign="top">Verb</th>
			<th align="left" valign="top">Purpose</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td valign="top">entities (i.e. users)</td>
			<td valign="top">GET</td>
			<td valign="top">Get a list of entities</td>
		</tr>
		<tr>
			<td valign="top">entities/{uuid}</td>
			<td valign="top">GET</td>
			<td valign="top">Get a single entity by it's UUID</td>
		</tr>
		<tr>
			<td valign="top">entities</td>
			<td valign="top">POST/PUT</td>
			<td valign="top">Save an entity</td>
		</tr>
		<tr>
			<td valign="top">entities/{uuid}</td>
			<td valign="top">DELETE</td>
			<td valign="top">Delete an entity</td>
		</tr>
	</tbody>
</table>
