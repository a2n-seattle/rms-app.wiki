| Field         | Value                                                                                                          |
| ------------- | -------------------------------------------------------------------------------------------------------------- |
| Milestone:    | [Milestone](https://github.com/gp-seattle/rms-app/milestone/3)                                                 |
| Owner:        | Russell Nyrako                                                                                                 |
| Contributors: |                                                                                                                |
| Reviewer:     | Jeremy Yau                                                                                                     |
| Status:       | Approved                                                                                                       |

# Why?

**As a** Frontend Engineer

**I want** to display strings with proper capitalization

**So that** it looks nice.

_Put this as documentation on top of the class_

The way the router service was implemented is that it forces all input to be lower case. This is because there might be capitalization differences between people, so for ease of use, the design decision was made to make everything lowercase. Now that the main interface is an app service, we could probably remove that stipulation to make things look nicer.

# What?

The main task would be to create a new `DisplayName` field in the main database. This would be the `name` that the Frontend would display. The existing item name field would remain as the key to the database and would remain in lowercase.

# How?

## Task Breakdown

1. Modify the main schema to have a `displayName` field

2. Change `CreateItem` to properly populate the new `displayName` field with the name that is passed in.

    1. In this change, change the way that the `name` field is populated to explicitly force lowercase of the incoming name.

    2.  Need to change the corresponding unit tests to account for the `displayName` addition.

3. Disable force lowercase for the router.

    1. Need to make corresponding test changes

        1. Need to make the change in DB constants to change everything to have the first letter uppercase.

        2. Corresponding change in the DBSeeds to expect uppercase variables.

4. [Low Priority] Implement `displayTags` field for the `Tags` table, using the same logic.

5. [Low Priority] Implement `batchDisplayName` field for the `Batch` table, using the same logic.

## Acceptance Criteria

| Scenario                                                  | Expected Response                                                  |
| --------------------------------------------------------- | ------------------------------------------------------------------ |
| When a uppercase name is passed into `AddItem`            | Will create a item with a uppercase display name                   |
| When a wrongly cased name is passed into `GetItem`        | Will get the item correctly                                        |

_These scenarios should be written up as tests, using the following naming convention:_

_'will \<have expected response\> when \<a certain input is given\>'_