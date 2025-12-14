# Meteor + Rspack + Vue3 + Unplugin Fonts?

Created using:

```sh
meteor create --vue --release 3.4-rc.1 meteor-vuefonts-reproduction
```

... with the following major changes:

- Installed https://github.com/cssninjaStudio/unplugin-fonts
- Commented out config for `"postcss-loader"` (but try it out, fixes error messages but fonts don't load)
- Gave elements random fonts in `imports/ui/views/Home.vue`

**Keep in mind, the readme does say (regarding Webpack), "Warning Not implemented yet"**.

---

Original Readme

# Meteor + Vue3 + Vite

This is a simple example of how to use Vue3 with Meteor.

## How to use

1. Clone this repo
2. Run `meteor npm install`
3. Run `meteor`
4. Open `http://localhost:3000` in your browser

## Libraries used

- [Vue3](https://v3.vuejs.org/)
- [Vite](https://vitejs.dev/)
- [Vue Router](https://next.router.vuejs.org/)
- [Meteor](https://www.meteor.com/)
- [Vue Meteor Tracker](https://github.com/meteor-vue/vue-meteor-tracker)
- [Tailwind CSS](https://tailwindcss.com/)
