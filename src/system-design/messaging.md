Fanout-on-read vs Fanout-on-write %TODO%
Back pressure %TODO%
Poison event %TODO%
Integration event service %TODO%
Event Recycling %TODO%

## Business tracing
EventId, Correlation id, conversation id, initiator id %TODO%

    EventId is for idempotancy.
    CorrelationId and conversationid are only for tracability purposes.  
    InitiatorId is both for idempotancy and tracability purposes. why for idempotecny? because when a consumer fails to process a message and needs producer to republish the event, all related events might need to republish in order; because if a consumer fails to process an event might also fail to process dependent future events. So we need a way to find initiator of each event, which is previous event, to be able to republish those events in order.  
    Read newman building microservice and enterprise integration patterns about these.
    **classic defenition** (maybe in enterprise integration patterns): corrlationid is shared between events that trigger each other only not the whole business operations around single entity. if an entity have mutiple actions and triggers to change, each have its own correlationid through all the downstream affected services.  
    User1 > Issue Submitted (correlationid = c1) > Payment Added (correlationid = c1) > Accounting document registered (correlationid = c1)  
    User2 > Issue Approved (correlationid = c2) > License Generated (correlationid = c2)  
    **newman defention**: CorrelationId is same for all operations and events related to a single Issuance order. ConversationId plays correlationId with above classic defenition.
    It's a generaly practice to use initiator eventId as correlationId.

