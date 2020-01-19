# Introduction
This page outlines the changes made with each Convergence Release.

# Releases

* [1.0.0-rc.5 (Jan 19, 2020)](#100-rc5-jan-19-2020)
* [1.0.0-rc.4 (Jan 3, 2020)](#100-rc4-jan-3-2020)

## 1.0.0-rc.5 (Jan 19, 2020)
[1.0.0-rc.5 Release Milestone](https://github.com/convergencelabs/convergence-project/milestone/1?closed=1)

### Enhancements
#### General
  * **Convergence Omnibus Container Open Sourced ([#49](https://github.com/convergencelabs/convergence-project/issues/49))**: The Convergence Omnibus Container is no open source.
  * **Convergence Server Distribution Improvements([#29](https://github.com/convergencelabs/convergence-project/issues/29))**: A License, ReadMe, and configuration files were added.
  * **Query models by Id ([#31](https://github.com/convergencelabs/convergence-project/issues/31))**: Models can now be queried from the client by model id.
  * **Convergence Protocol published to Maven Central ([#38](https://github.com/convergencelabs/convergence-project/issues/38))**: The Convergence Protocol Scala implementation is now available in Maven Central.

#### Server
  * **Convergence Server Published to Maven Central ([#39](https://github.com/convergencelabs/convergence-project/issues/39))**: The Convergence Server is now available on Maven Central.
  * **Convergence Server Distribution Improvements([#29](https://github.com/convergencelabs/convergence-project/issues/29))**: A License, ReadMe, and configuration files were added.
  * **Cluster seed nodes handles ports ([#41](https://github.com/convergencelabs/convergence-project/issues/41))**: When specifying the CONVERGENCE_SEED_NODES environment variable, ports can now be specified.

### Bug Fixes
#### General
  * **Resync would fail due to out of order messages ([#63](https://github.com/convergencelabs/convergence-project/issues/63))**: When offline models resynchronized, occasionally operation acknowledgments were coming after the resync completion message.

#### Server
  * **Chat REST call properly returns Paged Data ([#74](https://github.com/convergencelabs/convergence-project/issues/74))**: The REST call for getting CHAT info now properly returns a paged data structure.
  * **Chat Room errors when client disconnects ([#59](https://github.com/convergencelabs/convergence-project/issues/59))**: The process for handling a client that disconnected from a Chat Room without leaving has been improved.
  * **Session timeout can't be set via REST ([#57](https://github.com/convergencelabs/convergence-project/issues/57))**: The exception when trying to set the session timeout via rest has been fixed.
  * **Same client can't resubscribe to a model ([#54](https://github.com/convergencelabs/convergence-project/issues/57))**: A client that subscribes and deletes a model, can now resubscribe to that model.
  * **Default config file is now correct ([#48](https://github.com/convergencelabs/convergence-project/issues/48))**: The default value of the config file was pointing to the wrong place.
  * **Scallop Help not displayed ([#51](https://github.com/convergencelabs/convergence-project/issues/51))**: Command line help was not being displayed.
  * **CLI application name was wrong ([#50](https://github.com/convergencelabs/convergence-project/issues/50))**: When launching the server, the name was wrong.
  
#### Admin Console
  * **Collection pagination is fixed ([#75](https://github.com/convergencelabs/convergence-project/issues/75))**: Pagination in the collection screen is now working.
  * **Chat pagination is fixed ([#73](https://github.com/convergencelabs/convergence-project/issues/73))**: Pagination in the chat screen is now working.
  * **Domain card chat link is fixed ([#71](https://github.com/convergencelabs/convergence-project/issues/71))**: The chat link on the domain card in the dashboard now works.
  * **Sorting Chats by id throws an exception ([#72](https://github.com/convergencelabs/convergence-project/issues/72))**: Sorting by id on the chats screen no longer throws an exception.
  * **Admin console doesn't log you out when session expires ([#10](https://github.com/convergencelabs/convergence-project/issues/10))**: The Admin Console now logs the user out when their session expires.
  * **Edit state is now maintained when editing model source ([#44](https://github.com/convergencelabs/convergence-project/issues/44))**: When editing the source of a model, after the user saves the source the tree view will still be in edit mode.
  * **A newly added node in a model is now selected ([#43](https://github.com/convergencelabs/convergence-project/issues/43))**: When adding a model element, that element is now properly selected.

#### Client
  * **Open models not purged from offline store. ([#60](https://github.com/convergencelabs/convergence-project/issues/60))**: If a user unloaded the page without disconnecting, any open models would be stuck in the offline store.
  * **Not all operations deleted when model deleted. ([#61](https://github.com/convergencelabs/convergence-project/issues/61))**: When deleting a model, only the first operation was deleted.
  * **OfflineModelDownloadCompletedEvent not fired. ([#46](https://github.com/convergencelabs/convergence-project/issues/46))**: This event is now properly fired when synchronization completes.
  * **Exception if model query returns no results. ([#42](https://github.com/convergencelabs/convergence-project/issues/42))**: When a model query returned no models, an exception was thrown.
  * **Model created during resync process doesn't sync to the server. ([#47](https://github.com/convergencelabs/convergence-project/issues/47))**: If model creation overlapped reconnection, then that model may not sync to the server.
  * **ModelService does not subscribe on first connection. ([#55](https://github.com/convergencelabs/convergence-project/issues/55))**: If the user started offline, and then went online, the ModelService would not subscribe to offline models.
  * **Model not removed from offline storage. ([#52](https://github.com/convergencelabs/convergence-project/issues/52))**: In certain cases a model stored offline was still stored locally after it was deleted.
  * **Disconnect event not fired on auth failure. ([#53](https://github.com/convergencelabs/convergence-project/issues/53))**: The ConvergenceDomain was not firing a DISCONNECTED event after an authentication failure.

## 1.0.0-rc.4 (Jan 3, 2020)
[1.0.0-rc.4 Release Milestone](https://github.com/convergencelabs/convergence-project/milestone/2?closed=1)

### Enhancements
#### General 
  * **Experimental offline support ([#6](https://github.com/convergencelabs/convergence-project/issues/6))**: Initial API to support offline editing of real time models.

#### Server
  * **Setting model permissions when creating models via REST ([#25](https://github.com/convergencelabs/convergence-project/issues/25))**: Model permissions can now be set when creating a model through the REST API.

#### Admin Console
  * **User API key support ([#8](https://github.com/convergencelabs/convergence-project/issues/8))**: Users can now create API keys that allow them to programmatically access the REST API.
  * **Domain User Last Login Time ([#11](https://github.com/convergencelabs/convergence-project/issues/11))**: The last login time of the domain users is now shown in the admin console.

#### Client
  * **Automatic reconnection ([#5](https://github.com/convergencelabs/convergence-project/issues/5))**: The Convergence client will now automatically reconnect when disconnected and the user operations will not be disrupted.
  * **Protocol options configuration ([#28](https://github.com/convergencelabs/convergence-project/issues/28))**: The web socket protocol can now be configured in the options.

### Bug Fixes

#### Server
  * **Model Query doesn't honor user model permissions ([#32](https://github.com/convergencelabs/convergence-project/issues/32))**: If world permissions were not set, but a user had permissions to a model, the model was not being returned in a query.
  * **Model REST PUT wipes out data ([#27](https://github.com/convergencelabs/convergence-project/issues/27))**: Performing a PUT on a model would create empty data in the model.
  * **Clients not removed from model when permissions change ([#25](https://github.com/convergencelabs/convergence-project/issues/25))**: When a users permissions were revoked from a model, the changes would not take effect until they closed and reopened it.
  * **Model permissions are not properly resolved ([#24](https://github.com/convergencelabs/convergence-project/issues/24))**: The override flag was not properly handled.
  * **JWT Auth sets last name as display name ([#23](https://github.com/convergencelabs/convergence-project/issues/23))**: When connecting with JWT, the last name was being put into the display name field.
  * **Editing a convergence user mixes up fields ([#13](https://github.com/convergencelabs/convergence-project/issues/13))**: When editing a Convergence user the server was putting the data in the wrong fields.
  * **Invalid pong timeout message on the server ([#14](https://github.com/convergencelabs/convergence-project/issues/14))**: The server was erroneously giving an error when a client timeout occurred.

#### Admin Console
  * **Model table context menu fixes ([#30](https://github.com/convergencelabs/convergence-project/issues/32))**: Clicking on the model context menu in the Models screen was unreliable.
  * **Collection breadcrumbs are incorrect ([#22](https://github.com/convergencelabs/convergence-project/issues/22))**: The bread crumbs on the collection page were incorrect.
  * **Collection pagination does not work ([#21](https://github.com/convergencelabs/convergence-project/issues/21))**: Collection pagination would show up, but did not work.
  * **User profile screen incorrect breadcrumbs ([#20](https://github.com/convergencelabs/convergence-project/issues/20))**: The bread crumbs on the user profile page were incorrect.
  * **Setting domain user password does not work ([#15](https://github.com/convergencelabs/convergence-project/issues/15))**: Attempting to set a domain user's password threw an error.
  * **Cannot create a convergence user without a first name ([#12](https://github.com/convergencelabs/convergence-project/issues/12))**: The admin console would not allow the creation of a Convergence user without a first name.
  * **Clicking browse on models pages does not refresh models ([#3](https://github.com/convergencelabs/convergence-project/issues/3))**: Clicking browse a second time would not refresh the results.
  * **Error when collection filter doesn't match any collections ([#2](https://github.com/convergencelabs/convergence-project/issues/2))**: An error from the collection autocomplete was thrown when no collections matched.

#### Client
  * **RealTimeModel never emits a deleted event. ([#19](https://github.com/convergencelabs/convergence-project/issues/19))**: The RealTimeModel class was not emitting the "deleted" event.
  * **Presence state messages are not sent ([#18](https://github.com/convergencelabs/convergence-project/issues/18))**: Presence state setting messages were not sent to the server.
  * **Model permissions changed event not emitted ([#17](https://github.com/convergencelabs/convergence-project/issues/17))**: When model permissions were changed an event was not emitted.
  * **Model version not updated before commit status change event ([#16](https://github.com/convergencelabs/convergence-project/issues/16))**: The model version was incorrect when a commit state changed event was emitted.
  * **ModelDeletedEvent fired by ModelService ([#9](https://github.com/convergencelabs/convergence-project/issues/9))**: The model "deleted" event was being fired by the ModelService instead of the RealTimeModel.
  * **Deleting and open model throws errors ([#7](https://github.com/convergencelabs/convergence-project/issues/7))**: If a model was open when it was deleted, several errors were thrown.
