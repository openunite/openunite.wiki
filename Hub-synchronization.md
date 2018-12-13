TODO: Investigate existing protocols for this. 

## Hub
Each installation of OpenUnite is called a hub. A hub can contain one or more groups, each with their own events. Hubs can connect with each other to share groups and events, making it a distributed network.

## Event synchronization
Each time an event is created, it gets synchronized with the network. 

## Peer synchronization
Each hub keeps a list of peer hubs they contact to announce their events and get the upcoming events from. All hubs come with one default peer host set by default: api.openunite.org

Each hub periodically updates its list of peers by getting the peer lists from the peers on the current list. Peers only make it to the list if they recently had an active event.
