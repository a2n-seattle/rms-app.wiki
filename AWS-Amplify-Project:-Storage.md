| Field         | Value                                                                                                          |
| ------------- | -------------------------------------------------------------------------------------------------------------- |
| Milestone:    | [Milestone](https://github.com/gp-seattle/rms-app/milestone/6)                                                 |
| Owner:        | ¯\\\_(ツ)\_/¯                                                                                                  |
| Contributors: |                                                                                                                |
| Reviewer:     | Jeremy Yau                                                                                                     |
| Status:       | In Progress                                                                                                    |

# Why?

**As a** user

**I want** see an image of what the item looks like

**So that** I can know what the item that I'm trying to borrow looks like.

_Put this as documentation on top of the class_

# What?

## Amplify Storage

> AWS Amplify Storage module provides a simple mechanism for managing user content for your app in public, protected or private storage buckets. The Storage category comes with built-in support for Amazon S3.
>
> There are two ways to add storage with Amplify - manual and automated. Both methods require the auth category with Amazon Cognito to also be enabled. If you are creating an S3 bucket from scratch, you should use the Automated Setup. However if you are reusing existing Cognito and S3 resources, you should opt for Manual Setup.

See [Amplify website](https://docs.amplify.aws/lib/storage/getting-started/q/platform/js) for more details.

Essentially, we would onboard onto Amplify Storage, so that we are able to upload and download photos to S3. There also requires other different tasks to be able to allow the frontend to be able to associate an image filename to the item.

# How?

## Task Breakdown

* Initiate Amplify Storage (0)
* Add `photo` string field in the the `items` table. (0)
  * Leave this field as optional
  * This allows the frontend to supply the filename of the image being uploaded. (Side Note: Frontend would need to create separate logic to create a random photo filename, to be able to supply to S3, or maybe S3 will figure it out for them??? ¯\\\_(ツ)\_/¯)
* Add ability to specify the `photo` filename field in the `AddItem` API. (1)
  * Don't really need to implement the ability for the router to do this, since photos don't make sense in the context of the router. Could though.
* Create new `UpdatePhoto` API to update the filename of the `photo`. (2)
* [Nice to Have / Frontend] Logic to delete picture of the item on `DeleteItem`
  * Alternative is to create a Lambda function to delete orphaned photos and have this Lambda function run once every month.
    * Alternative might be better, since we can then reuse photos if we accidentally delete an item or something.

## Acceptance Criteria

| Scenario                                                  | Expected Response                                                  |
| --------------------------------------------------------- | ------------------------------------------------------------------ |
| When a file is supplied to the Amplify upload API         | Will upload to S3                                                  |
| When a filename is supplied to the Amplify download API   | Will get photo from S3                                             |
| When a filename is supplied to the `AddItem` API          | Will store the filename in the `items` DynamoDB table              |
| When a new filename is supplied to the `UpdatePhoto` API  | Will update the filename in the `items` DynamoDB table             |

_These scenarios should be written up as tests, using the following naming convention:_

_'will \<have expected response\> when \<a certain input is given\>'_