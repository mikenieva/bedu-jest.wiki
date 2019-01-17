`
// lookup()
const lookup = (login, property) => {
  const user = users.find(u=> u.login === login);
  if (!user) {
    throw new Error("Could not find user");
  }
  if (!user.hasOwnProperty(property)) {
    throw new Error("Could not find property");
  }
  return user[property];
  // END
};
`