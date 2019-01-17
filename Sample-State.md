``` 
{
  **entities**: {
    servers: {
      20: {
        id: 20,
        server_name: "App Academy",
        image_url: "/assets/images/aA-logo.svg",
        server_channel_ids: [419, 1893]
      },
      460: {
        id: 460,
        server_name: "Michael's Circle",
        image_url: "/assets/images/michael.png"
      }
    },
    chat_channels: {
      419: {
        id: 419,
        channel_name: "2018-11-26-ny",
        server_id: 20,
        channel_message_ids: [27871, 27872]
      },
      1893: {
        id: 1893,
        channel_name: "general",
        server_id: 20
      }
    },
    channel_messages: {
      27871: {
        id: 27871,
        body: "I love App Academy!",
        author_id: 391,
        date_created: "2019-1-16T19:17:34-05:00"
      },
      27872: {
        id: 27872,
        body: "Me too!",
        author_id: 43,
        date_created: "2019-1-16T19:18:21-05:00"
      }
    },
    users: {
      391: {
        id: 391,
        name: "Stephen",
        authored_messages: [27871]
      },
      43: {
        id: 43,
        name: "Claire",
        authored_messages: [27872]
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Invalid username/password combination"]
  },
  session: {
    currentUserId: 391
  }
}

```