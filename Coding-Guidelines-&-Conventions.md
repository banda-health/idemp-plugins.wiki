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