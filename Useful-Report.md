I found it useful to use a Reports Module to show user registrations and their status. The SQL below, changing the date as required, will show the important information:

`SELECT        CreatedOnDate as [Date/Time], Users.Username, Users.FirstName, Users.LastName, Users.Email, UserPortals.IsDeleted as Deleted, UserPortals.Authorised
FROM            Users INNER JOIN
                         UserPortals ON Users.UserID = UserPortals.UserId where CreatedOnDate > '2015-01-26'`

