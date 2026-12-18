# TimecardPayClass

A pay class that time and expense entries can use, such as regular or overtime hours. Pay classes belong to a private label and can only be read.

CRUD Access - READ

<table>
    <colgroup>
        <col width="20%" />
        <col width="20%" />
        <col width="20%" />
        <col width="20%" />
        <col width="20%" />
    </colgroup>
    <thead>
        <tr class="header">
            <th>TimecardPayClass fields</th>
            <th>Type</th>
            <th>Description</th>
            <th>Not null</th>
            <th>Read-only</th>
        </tr>
    </thead>
    <tbody>
        <tr class="even">
            <td>id</td>
            <td>Integer</td>
            <td>Unique identifier for this entity.</td>
            <td>X</td>
            <td>X</td>
        </tr>
        <tr class="odd">
            <td>billRateField</td>
            <td>String (30)</td>
            <td>Name of the field the bill rate comes from.</td>
            <td></td>
            <td>X</td>
        </tr>
        <tr class="even">
            <td>classType</td>
            <td>String (10)</td>
            <td>Type of pay class.</td>
            <td>X</td>
            <td>X</td>
        </tr>
        <tr class="odd">
            <td>clientMarkupFactor</td>
            <td>Double</td>
            <td>Markup factor applied to the client bill rate.</td>
            <td></td>
            <td>X</td>
        </tr>
        <tr class="even">
            <td>display</td>
            <td>String (100)</td>
            <td>Name shown for the pay class.</td>
            <td></td>
            <td>X</td>
        </tr>
        <tr class="odd">
            <td>enabled</td>
            <td>Boolean</td>
            <td>Indicates whether the pay class is enabled.</td>
            <td></td>
            <td>X</td>
        </tr>
        <tr class="even">
            <td>excludeFromInvoicing</td>
            <td>Integer</td>
            <td>Indicates whether hours in this pay class are left off invoices.</td>
            <td></td>
            <td>X</td>
        </tr>
        <tr class="odd">
            <td>excludeFromPayrolling</td>
            <td>Integer</td>
            <td>Indicates whether hours in this pay class are left out of payroll.</td>
            <td></td>
            <td>X</td>
        </tr>
        <tr class="even">
            <td>isRegularHoursClass</td>
            <td>Boolean</td>
            <td>Indicates whether this is the regular hours pay class.</td>
            <td></td>
            <td>X</td>
        </tr>
        <tr class="odd">
            <td>markupFactor</td>
            <td>Double</td>
            <td>Markup factor applied to the pay rate.</td>
            <td>X</td>
            <td>X</td>
        </tr>
        <tr class="even">
            <td>name</td>
            <td>String (100)</td>
            <td>Name of the pay class.</td>
            <td>X</td>
            <td>X</td>
        </tr>
        <tr class="odd">
            <td>payRateField</td>
            <td>String (30)</td>
            <td>Name of the field the pay rate comes from.</td>
            <td></td>
            <td>X</td>
        </tr>
        <tr class="even">
            <td>privateLabel</td>
            <td>To-one association</td>
            <td>The private label this pay class belongs to.</td>
            <td>X</td>
            <td>X</td>
        </tr>
        <tr class="odd">
            <td>sortOrder</td>
            <td>Integer</td>
            <td>Order in which the pay class is listed.</td>
            <td>X</td>
            <td>X</td>
        </tr>
    </tbody>
</table>

