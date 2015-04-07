**Commit:** [722c0b9] (https://github.com/CMPUT301W15T10/301-Project/commit/722c0b9643577ab9df20dd7c8fc3fc8b448f3cb2)     
**User:** Jordan  
**Description:**  Used the refactor-->rename tool to change our ClaimSaves util into LocalClaimSaver. Did this because we will now be needing a RemoteClaimSaver as well. 

**Commit:** [56059a9] (https://github.com/CMPUT301W15T10/301-Project/commit/56059a9d000ff820e2a7211f88a90c5f1608bcf4)  
**User:** Edmond  
**Description:**  
<table>
  <tr>
    <th>From</th>
    <th>To</th>
  </tr>
  <tr>
    <td><code>Claim.Builder#copyFrom(Claim)</code></td>
    <td><code>Claim#edit()</code></td>
  </tr>
  <tr>
    <td><code>Expense.Builder#copyFrom(Expense)</code></td>
    <td><code>Expense#edit()</code></td>
  </tr>
  <tr>
    <td><code>Expense.Builder#amountInBigDecimal(BigDecimal)</code></td>
    <td><code>Expense.Builder#amount(BigDecimal)</code></td>
  </tr>
  <tr>
    <td><code>ClaimUtils.nonNullOrThrow(…)</code></td>
    <td>now returns the object if it is not null, <br>e.g. 
    <pre>
UUID maybeNull = …; 
UUID neverNull = ClaimUtils.nonNullOrThrow(maybeNull, "id");</pre>
    </td>
  </tr>
  <tr>
    <td>Destination String and reason String</td>
    <td>Destination class, includes location, name, and reason</td>
  </tr>
</table>

**Commit:** [7dc3a49] (https://github.com/CMPUT301W15T10/301-Project/commit/7dc3a4982f4211687d43e15002527287fbbd2eff)  
**User:** Morgan  
**Description:** Changed how the Uri for a receipt was determined. Will now be able to use it for multiple activities.

**Commit:** [926cc4b] (https://github.com/CMPUT301W15T10/301-Project/commit/926cc4b79be06b52eb1552f85dd3b9c1cb75c402)  
**User:** Morgan  
**Description:** Changed how we transfer data around from using parcelable to just passing the ids and getting them from a central list. This makes the transfers faster, and made it cleaner because there are now far fewer copies of Claim/Expenses being passed around.  

**Commit:** [f78b81f] (https://github.com/CMPUT301W15T10/301-Project/commit/f78b81fa4c8e9fdfe119f211e7eb8b51051c3c50)  
**User:** Morgan  
**Description:** Changed how we store receipts to use Base64 string. This makes it so they are automatically uploaded to elasticsearch.

**Commit:** [60cf9b8] (https://github.com/CMPUT301W15T10/301-Project/commit/60cf9b84bb06d5bb24c840d6223058d5298ea621) and [p8793ac2] (https://github.com/CMPUT301W15T10/301-Project/commit/8793ac21a5c2c7f5aa57b62c45c74d1503c11ffb)

**User:** Blaine

**Description:** Moved LocalClaimSaves and RemoteSaver to serialization to make their intentions more obvious. Accidentally split into two commits as I forgot to add

**Commit:** [20b17f3] (https://github.com/CMPUT301W15T10/301-Project/commit/20b17f3560722829b554d675c46478f504136975)

**User:** Blaine

**Description:** Moved nonNullOrThrow to a normal Utils class instead of ClaimUtils. Also deleted ClaimUtils