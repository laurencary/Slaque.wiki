```js 
{
    entities: {
        currentWorkspace: {
            currentWorkspaceUserId: 1,
            currentWorkspaceId: 2,
            otherWorkspaces: [1]
        },

        workspaces: {
            1: {
                id: 1,
                name: "App Academy",
                owner: false
            }, 
            2: {
                id: 2,
                name: "Bay Area Ultimate",
                owner: true
            }
        },

        workspaceUsers: {
            1: {
                id: 1,
                userId: 1,
                fullName: "Lauren Cary",
                displayName: "LC",
                title: "FAB Captain"
            },
            3: {
                id: 3,
                userId: 2,
                fullName: "Austin Cary",
            },
            5: {
                id: 5,
                userId: 4,
                fullName: "Devon Armstrong",
                pronunciation: "d-EH-v-ih-n"
            }
        },

        channels: {
            1: {
                id: 1,
                name: "fab-ultimate",
                ownerId: 4,
                description: "club team in the bay area"
            },
            2: {
                id: 2,
                name: "south-bay-rec-league",
                ownerId: 1,
                description: "space for south bay rec league announcements and sub requests"
            }
        },

        channelSubscriptions: {
            1: {
                id: 1,
                userId: 1,
                channelId: 1
            },
            2: {
                id: 2,
                userId: 2,
                channelId: 1
            },
            3: {
                id: 3,
                userId: 4,
                channelId: 2
            },
            4: {
                id: 4,
                userId: 1,
                channelId: 2
            },
        },

        directMessages: {
            1: {
                id: 1,
                workspaceUsers: [1, 2]
            },
            2: {
                id: 2,
                workspaceUsers: [1, 4]
            }
        },

        messages: {
            1: {
                id: 1,
                authorId: 1,
                content: "Great practice yesterday!",
                messageableType: "channel",
                messageableId: 1,
                createdAt: "2023-05-22 13:33:06 -0800"
            },
            2: {
                id: 2,
                authorId: 1,
                content:  "What's up?",
                messageableType: "directMessage",
                messageableId: 2,
                createdAt: "2023-05-21 13:33:06 -0800"
            },
            3: {
                id: 3,
                authorId: 4,
                content: "Excited for today's game!",
                messageableType: "directMessage",
                messageableId: 2,
                createdAt: "2023-05-25 13:33:06 -0800"
            },
            4: {
                id: 4,
                authorId: 2,
                content:  "Is the practice plan ready?",
                messageableType: "directMessage",
                messageableId: 3,
                createdAt: "2023-05-15 13:33:06 -0800"
            },
            5: {
                id: 5,
                authorId: 1,
                content: "almost",
                messageableType: "directMessage",
                messageableId: 3,
                createdAt: "2023-05-15 13:33:06 -0800"
            }
        },
    },
    ui: {
        loading: true/false,
        modal: true/false
    },

    errors: {
        login: ["Invalid credentials. Please try again."]
    },

    session: { currentUserId: 1 }
}
```