
<pre><code>

firebaseAuth.createUserWithEmailAndPassword(email, pwd).addOnCompleteListener(SignUpActivity.this, new OnCompleteListener<AuthResult>() {

                        @Override

                        public void onComplete(@NonNull Task<AuthResult> task) {




                            //가입 성공시

                            if (task.isSuccessful()) {

                                mDialog.dismiss();




                                FirebaseUser user = firebaseAuth.getCurrentUser();

                                String uid = user.getUid();

                                String name = mName.getText().toString().trim();







                                //해쉬맵 테이블을 파이어베이스 데이터베이스에 저장

                                HashMap<Object, String> hashMap = new HashMap<>();




                                hashMap.put("uid", uid);

                                hashMap.put("email", email);

                                hashMap.put("name",name);




                                FirebaseDatabase database = FirebaseDatabase.getInstance();

                                DatabaseReference reference = database.getReference("Users");

                                reference.child(uid).setValue(hashMap);


</code></pre>
