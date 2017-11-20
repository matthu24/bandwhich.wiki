create_table "albums", force: :cascade do |t|
    t.integer "user_id", null: false
    t.string "title", null: false
    t.date "date", null: false
    t.string "genre"
    t.string "image_file_name"
    t.string "image_content_type"
    t.integer "image_file_size"
    t.datetime "image_updated_at"
    t.index ["date"], name: "index_albums_on_date"
    t.index ["title"], name: "index_albums_on_title"
  end

  create_table "tracks", force: :cascade do |t|
    t.integer "user_id"
    t.integer "album_id"
    t.string "title"
    t.integer "track_num"
    t.integer "duration"
    t.boolean "download"
    t.string "audio_file_name"
    t.string "audio_content_type"
    t.integer "audio_file_size"
    t.datetime "audio_updated_at"
  end

  create_table "users", force: :cascade do |t|
    t.string "password_digest", null: false
    t.string "session_token", null: false
    t.string "username", null: false
    t.string "band"
    t.text "bio"
    t.string "location"
    t.string "banner_url"
    t.string "background_img_url"
    t.string "email", null: false
    t.string "image_file_name"
    t.string "image_content_type"
    t.integer "image_file_size"
    t.datetime "image_updated_at"
    t.index ["band"], name: "index_users_on_band"
  end
