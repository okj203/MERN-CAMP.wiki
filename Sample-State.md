```{
  entities: {
    users: {
      10: {
        id: 10,
        username: "user10",
        email: "user10@gmail.com"
      }
    }

    lessons: {
      1: {
        id: 1,
        lesson_title: "A",
        teacher_id: 10
      }
      2: {
        id: 2,
        lesson_title: "B",
        teacher_id: 11
      }
    }

    schedules: {
      1: {
        id: 1,
        teacher_id: 10,
        date: 00-00-0000,
        time: 00-00-0000,
        edit: 00-00-0000,
        cancel: false
      }

      2: {
        id: 2,
        teacher_id: 11,
        date: 00-00-0000,
        time: 00-00-0000,
        edit: 00-00-0000,
        cancel: false
      }
    }

    reviews: {
      1: {
        id: 1,
        reviewer_id: 10,
        teacher_id: 1,
        body: ""
      }

      2: {
        id: 2,
        reviewer_id: 11,
        teacher_id: 2,
        body: ""
      }
    }

    session: { currentUserId: 10 }

    errors: {
      login: ["Incorrect username/password"],
      reviewForm: ["Review body cannot be blank"]
    }
  }
}
